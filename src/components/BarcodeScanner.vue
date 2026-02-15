<template>
  <div class="scanner">
    <div class="scanner-card">
      <div class="video-wrap">
        <video ref="videoRef" class="video" muted playsinline autoplay />
        <div v-if="streamActive" class="scan-line" aria-hidden="true" />
        <div v-if="!streamActive && !error" class="placeholder">
          カメラを起動してください
        </div>
        <div v-else-if="error" class="error-msg">
          {{ error }}
        </div>
      </div>

      <div class="controls">
        <button
          v-if="!streamActive"
          type="button"
          class="btn btn-primary"
          :disabled="loading"
          @click="startCamera"
        >
          {{ loading ? '起動中…' : 'カメラを起動' }}
        </button>
        <button
          v-else
          type="button"
          class="btn btn-secondary"
          @click="stopCamera"
        >
          カメラを停止
        </button>
      </div>

      <!-- 読み取り範囲・状態の可視化（デバッグ用） -->
      <div v-if="streamActive" class="scan-debug">
        <p class="scan-debug-title">読み取り状況</p>
        <div class="scan-debug-row">
          <span class="scan-debug-label">試行回数:</span>
          <span class="scan-debug-value">{{ scanAttempts }}</span>
        </div>
        <div class="scan-debug-row">
          <span class="scan-debug-label">最後の結果:</span>
          <span class="scan-debug-value scan-debug-error">{{ lastScanError || '—' }}</span>
        </div>
        <p class="scan-debug-caption">下はカメラの生映像です。0° / 90° を順に試して解析しています。</p>
        <canvas ref="previewCanvasRef" class="scan-preview" />
      </div>

      <div v-if="lastResult" class="result result-ok">
        <p class="result-label">読み取り結果</p>
        <p class="result-value">{{ lastResult }}</p>
        <p class="result-format" v-if="lastFormat">形式: {{ lastFormat }}</p>
        <p class="result-format">最後に確定した読み取り時の向き: {{ lastRotationDeg }}°</p>
      </div>
      <div v-else-if="streamActive" class="result hint">
        バーコードを赤線に合わせてください
      </div>
    </div>

    <!-- スマホで HTTP のときの案内 -->
    <p v-if="!isSecureContext" class="https-notice">
      スマホではカメラを利用できません。HTTPS のページで開くか、PC の localhost で試してください。
    </p>
  </div>
</template>

<script setup>
import { ref, onUnmounted } from 'vue'
import {
  BrowserMultiFormatReader,
  DecodeHintType,
  BinaryBitmap,
  HybridBinarizer,
  HTMLCanvasElementLuminanceSource,
  NotFoundException,
} from '@zxing/library'

const videoRef = ref(null)
const previewCanvasRef = ref(null)
const streamActive = ref(false)
const loading = ref(false)
const error = ref('')
const lastResult = ref('')
const lastFormat = ref('')
const lastRotationDeg = ref(0)
const scanAttempts = ref(0)
const lastScanError = ref('')

const isSecureContext = typeof window !== 'undefined' && window.isSecureContext

let codeReader = null
let stream = null
let previewInterval = null
let decodeInterval = null
// 端末によって生の映像の向きがずれることがあるため、0° と 90° を試す（0° を先に試して誤読を減らす）
const DECODE_ROTATIONS = [0, 90]
// 中央を拡大してデコード（0.7 = 画面中央70%を引き伸ばす）。離れた距離でもバーコードが十分なピクセルで読める
const DECODE_CENTER_ZOOM = 0.7
// 誤検知対策: 同じ結果が連続で出たときだけ表示する
let lastDecodedText = ''
let confirmCount = 0
const CONFIRM_TIMES = 2
const MIN_LENGTH = 4

async function startCamera() {
  if (!videoRef.value) return
  loading.value = true
  error.value = ''
  lastResult.value = ''
  lastFormat.value = ''
  lastRotationDeg.value = 0
  lastDecodedText = ''
  confirmCount = 0
  scanAttempts.value = 0
  lastScanError.value = ''

  try {
    if (!navigator.mediaDevices?.getUserMedia) {
      throw new Error('カメラにアクセスできません。スマホの場合は HTTPS のページで開いてください。')
    }
    const hints = new Map()
    hints.set(DecodeHintType.TRY_HARDER, true)
    codeReader = new BrowserMultiFormatReader(hints, 150)

    // 展示会などやや離れた距離から読むため、解像度は高めを要求（落ちたらフォールバック）
    // スマホでは getVideoInputDevices + exact deviceId が失敗しやすいので facingMode のみ
    const tryConstraints = [
      { video: { facingMode: 'environment', width: { ideal: 1920 }, height: { ideal: 1080 } } },
      { video: { facingMode: 'user', width: { ideal: 1920 }, height: { ideal: 1080 } } },
      { video: { facingMode: 'environment', width: { ideal: 1280 }, height: { ideal: 720 } } },
      { video: { facingMode: 'user', width: { ideal: 1280 }, height: { ideal: 720 } } },
      { video: true },
    ]
    let lastErr = null
    for (const constraints of tryConstraints) {
      try {
        stream = await navigator.mediaDevices.getUserMedia(constraints)
        break
      } catch (e) {
        lastErr = e
      }
    }
    if (!stream) throw lastErr || new Error('カメラを取得できませんでした')

    videoRef.value.srcObject = stream
    streamActive.value = true
    await new Promise((resolve, reject) => {
      const video = videoRef.value
      video.onloadedmetadata = () => video.play().then(resolve).catch(reject)
      video.onerror = () => reject(new Error('ビデオの再生に失敗しました'))
    })
    await new Promise((r) => setTimeout(r, 300))

    startPreviewLoop()
    startDecodeLoop()
  } catch (e) {
    if (e.name === 'NotAllowedError') {
      error.value = 'カメラの使用が許可されていません。ブラウザの設定でカメラを許可してください。'
    } else if (e.name === 'NotFoundError') {
      error.value = 'カメラが見つかりません'
    } else if (e.name === 'SecurityError' || e.message?.includes('secure')) {
      error.value = 'カメラを使うには HTTPS で開いてください。（例: 本番URLや ngrok など）'
    } else {
      error.value = e.message || 'カメラの起動に失敗しました'
    }
  } finally {
    loading.value = false
  }
}

function startPreviewLoop() {
  stopPreviewLoop()
  previewInterval = setInterval(() => {
    const video = videoRef.value
    const canvas = previewCanvasRef.value
    if (!video || !canvas || video.readyState < 2) return
    const w = video.videoWidth
    const h = video.videoHeight
    if (w === 0 || h === 0) return
    if (canvas.width !== w || canvas.height !== h) {
      canvas.width = w
      canvas.height = h
    }
    const ctx = canvas.getContext('2d')
    if (!ctx) return
    drawVideoToCanvasWithRotation(video, canvas, 0)
  }, 250)
}

function stopPreviewLoop() {
  if (previewInterval) {
    clearInterval(previewInterval)
    previewInterval = null
  }
}

function drawVideoToCanvasWithRotation(video, canvas, deg) {
  const w = video.videoWidth
  const h = video.videoHeight
  if (w === 0 || h === 0) return
  const cw = deg === 90 ? h : w
  const ch = deg === 90 ? w : h
  canvas.width = cw
  canvas.height = ch
  const ctx = canvas.getContext('2d')
  if (!ctx) return
  ctx.save()
  if (deg === 90) {
    ctx.translate(h, 0)
    ctx.rotate(90 * (Math.PI / 180))
    ctx.drawImage(video, 0, 0, w, h, 0, 0, w, h)
  } else {
    ctx.drawImage(video, 0, 0, w, h, 0, 0, w, h)
  }
  ctx.restore()
}

function startDecodeLoop() {
  stopDecodeLoop()
  const decodeCanvas = document.createElement('canvas')
  const zoomCanvas = document.createElement('canvas')
  const decode = () => {
    if (!streamActive.value || !codeReader || !videoRef.value) return
    const video = videoRef.value
    if (video.readyState < 2) {
      decodeInterval = setTimeout(decode, 180)
      return
    }
    const w = video.videoWidth
    const h = video.videoHeight
    if (w === 0 || h === 0) {
      decodeInterval = setTimeout(decode, 180)
      return
    }
    scanAttempts.value += 1
    let lastErr = null
    for (const deg of DECODE_ROTATIONS) {
      try {
        drawVideoToCanvasWithRotation(video, decodeCanvas, deg)
        const cw = decodeCanvas.width
        const ch = decodeCanvas.height
        const z = DECODE_CENTER_ZOOM
        const sx = (1 - z) * 0.5 * cw
        const sy = (1 - z) * 0.5 * ch
        const sw = z * cw
        const sh = z * ch
        zoomCanvas.width = cw
        zoomCanvas.height = ch
        const zctx = zoomCanvas.getContext('2d')
        if (zctx) {
          zctx.drawImage(decodeCanvas, sx, sy, sw, sh, 0, 0, cw, ch)
        }
        const canvasForDecode = zctx ? zoomCanvas : decodeCanvas
        const luminance = new HTMLCanvasElementLuminanceSource(canvasForDecode)
        const binarizer = new HybridBinarizer(luminance)
        const bitmap = new BinaryBitmap(binarizer)
        const result = codeReader.decodeBitmap(bitmap)
        if (result) {
          lastScanError.value = ''
          const text = result.getText()
          if (text.length >= MIN_LENGTH) {
            if (text === lastDecodedText) {
              confirmCount += 1
              if (confirmCount >= CONFIRM_TIMES) {
                lastResult.value = text
                lastFormat.value = result.getBarcodeFormat()
                lastRotationDeg.value = deg
              }
            } else {
              lastDecodedText = text
              confirmCount = 1
            }
          }
          decodeInterval = setTimeout(decode, 180)
          return
        }
      } catch (e) {
        lastErr = e
      }
    }
    lastScanError.value = lastErr instanceof NotFoundException ? '検出なし' : (lastErr?.name || lastErr?.message || '検出なし')
    decodeInterval = setTimeout(decode, 180)
  }
  decode()
}

function stopDecodeLoop() {
  if (decodeInterval) {
    clearTimeout(decodeInterval)
    decodeInterval = null
  }
}

function stopCamera() {
  streamActive.value = false
  stopPreviewLoop()
  stopDecodeLoop()
  if (stream) {
    stream.getTracks().forEach((t) => t.stop())
    stream = null
  }
  if (videoRef.value) {
    videoRef.value.srcObject = null
  }
}

onUnmounted(() => {
  stopCamera()
})
</script>

<style scoped>
.scanner {
  width: 100%;
  max-width: 520px;
}
.scanner-card {
  background: #16213e;
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid #0f3460;
}
.video-wrap {
  position: relative;
  aspect-ratio: 4/3;
  background: #0f3460;
}
.video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
.scan-line {
  position: absolute;
  left: 10%;
  right: 10%;
  top: 50%;
  margin-top: -1px;
  height: 2px;
  background: #e94560;
  pointer-events: none;
}
.placeholder,
.error-msg {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #8892b0;
  padding: 1rem;
  text-align: center;
}
.error-msg {
  color: #e07a7a;
}
.controls {
  padding: 1rem 1.5rem;
  display: flex;
  justify-content: center;
  gap: 0.75rem;
}
.btn {
  padding: 0.6rem 1.25rem;
  border: none;
  border-radius: 8px;
  font-size: 0.95rem;
  font-weight: 500;
  cursor: pointer;
  transition: opacity 0.2s;
}
.btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}
.btn-primary {
  background: #e94560;
  color: #fff;
}
.btn-primary:hover:not(:disabled) {
  opacity: 0.9;
}
.btn-secondary {
  background: #0f3460;
  color: #a0aec0;
}
.btn-secondary:hover {
  background: #1a3a5c;
}
.result {
  padding: 1rem 1.5rem 1.5rem;
  border-top: 1px solid #0f3460;
}
.result-label {
  margin: 0 0 0.25rem;
  font-size: 0.75rem;
  color: #8892b0;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
.result-value {
  margin: 0;
  font-size: 1.1rem;
  font-family: ui-monospace, monospace;
  word-break: break-all;
  color: #a8e6cf;
}
.result-format {
  margin: 0.25rem 0 0;
  font-size: 0.85rem;
  color: #8892b0;
}
.result.hint {
  border-top-color: #0f3460;
}
.result.hint .result-label {
  display: none;
}
.result.hint {
  font-size: 0.9rem;
  color: #8892b0;
}
.result-ok {
  background: rgba(168, 230, 207, 0.12);
  border-top: 2px solid #a8e6cf;
}
.result-ok .result-value {
  font-weight: 600;
}
.scan-debug {
  padding: 1rem 1.5rem;
  border-top: 1px solid #0f3460;
  background: rgba(0, 0, 0, 0.2);
}
.scan-debug-title {
  margin: 0 0 0.5rem;
  font-size: 0.8rem;
  font-weight: 600;
  color: #a0aec0;
}
.scan-debug-row {
  margin-bottom: 0.25rem;
  font-size: 0.85rem;
}
.scan-debug-label {
  color: #8892b0;
  margin-right: 0.5rem;
}
.scan-debug-value {
  color: #e2e8f0;
}
.scan-debug-error {
  color: #f6ad55;
  word-break: break-all;
}
.scan-debug-caption {
  margin: 0.5rem 0 0.5rem;
  font-size: 0.75rem;
  color: #8892b0;
}
.scan-preview {
  display: block;
  width: 100%;
  max-width: 240px;
  height: auto;
  border: 2px solid #0f3460;
  border-radius: 6px;
  background: #000;
}
.https-notice {
  margin: 1rem 1.5rem 0;
  padding: 0.75rem 1rem;
  font-size: 0.85rem;
  color: #f6ad55;
  background: rgba(246, 173, 85, 0.15);
  border-radius: 8px;
  border: 1px solid rgba(246, 173, 85, 0.4);
}
</style>
