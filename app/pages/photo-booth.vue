<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, ref } from 'vue'
import { ArrowLeft, Camera, Check, ChevronLeft, Download, RefreshCw, RotateCw, Trash2, Upload, X } from '@lucide/vue'

type BoothTemplate = { id: number; name: string; subtitle: string; slots: number; accent: string }
const PHOTO_FRAME_WIDTH = 780
const PHOTO_FRAME_HEIGHT = 610
const PHOTO_FRAME_RATIO = PHOTO_FRAME_WIDTH / PHOTO_FRAME_HEIGHT
const STRIP_WIDTH = 900
const STRIP_PADDING = 60
const STRIP_GAP = 28
const STRIP_FOOTER_HEIGHT = 190
const templates: BoothTemplate[] = [
  { id: 1, name: 'Satu Momen', subtitle: '1 foto • simpel dan manis', slots: 1, accent: '#a51d2d' },
  { id: 2, name: 'Dua Cerita', subtitle: '2 foto • berdua lebih seru', slots: 2, accent: '#a51d2d' },
  { id: 3, name: 'Tiga Kenangan', subtitle: '3 foto • satu strip penuh cerita', slots: 3, accent: '#a51d2d' },
]

const selectedTemplate = ref<BoothTemplate | null>(null)
const photos = ref<string[]>([])
const photoPositions = ref<Array<{ x: number; y: number }>>([])
const draggedPhoto = ref<{
  index: number
  pointerId: number
  startX: number
  startY: number
  startPositionX: number
  startPositionY: number
  overflowX: number
  overflowY: number
} | null>(null)
const activeStep = ref<'templates' | 'camera' | 'result'>('templates')
const facingMode = ref<'user' | 'environment'>('user')
const video = ref<HTMLVideoElement | null>(null)
const stream = ref<MediaStream | null>(null)
const photoInput = ref<HTMLInputElement | null>(null)
const cameraError = ref('')
const photoError = ref('')
const isStarting = ref(false)
const isDownloading = ref(false)
const isLoadingPhoto = ref(false)
const slots = computed(() => selectedTemplate.value?.slots ?? 0)
const isComplete = computed(() => slots.value > 0 && photos.value.length === slots.value)

onBeforeUnmount(stopCamera)

async function selectTemplate(template: BoothTemplate) {
  selectedTemplate.value = template
  photos.value = []
  photoPositions.value = []
  activeStep.value = 'camera'
  await nextTick()
  startCamera()
}

async function startCamera() {
  stopCamera()
  cameraError.value = ''
  if (!navigator.mediaDevices?.getUserMedia) {
    cameraError.value = 'Browser ini belum mendukung akses kamera. Coba buka halaman ini di browser terbaru.'
    return
  }
  isStarting.value = true
  try {
    const nextStream = await navigator.mediaDevices.getUserMedia({
      audio: false,
      video: { facingMode: { ideal: facingMode.value }, width: { ideal: 1280 }, height: { ideal: 1600 } },
    })
    stream.value = nextStream
    if (video.value) {
      video.value.srcObject = nextStream
      await video.value.play()
    }
  } catch (error) {
    const name = error instanceof DOMException ? error.name : ''
    cameraError.value = name === 'NotAllowedError'
      ? 'Izin kamera belum diberikan. Aktifkan akses kamera dari pengaturan browser, lalu coba lagi.'
      : name === 'NotFoundError'
        ? 'Kamera tidak ditemukan di perangkat ini.'
        : 'Kamera tidak dapat dibuka. Pastikan halaman menggunakan HTTPS dan kamera tidak sedang dipakai aplikasi lain.'
  } finally {
    isStarting.value = false
  }
}

function stopCamera() {
  stream.value?.getTracks().forEach(track => track.stop())
  stream.value = null
  if (video.value) video.value.srcObject = null
}

async function switchCamera() {
  facingMode.value = facingMode.value === 'user' ? 'environment' : 'user'
  await startCamera()
}

function capturePhoto() {
  if (!video.value || !selectedTemplate.value || photos.value.length >= slots.value || video.value.videoWidth === 0) return
  const sourceRatio = video.value.videoWidth / video.value.videoHeight
  let sourceX = 0
  let sourceY = 0
  let sourceWidth = video.value.videoWidth
  let sourceHeight = video.value.videoHeight
  if (sourceRatio > PHOTO_FRAME_RATIO) {
    sourceWidth = video.value.videoHeight * PHOTO_FRAME_RATIO
    sourceX = (video.value.videoWidth - sourceWidth) / 2
  } else {
    sourceHeight = video.value.videoWidth / PHOTO_FRAME_RATIO
    sourceY = (video.value.videoHeight - sourceHeight) / 2
  }

  const canvas = document.createElement('canvas')
  canvas.width = Math.round(sourceWidth)
  canvas.height = Math.round(sourceHeight)
  const context = canvas.getContext('2d')
  if (!context) return
  if (facingMode.value === 'user') {
    context.translate(canvas.width, 0)
    context.scale(-1, 1)
  }
  context.drawImage(video.value, sourceX, sourceY, sourceWidth, sourceHeight, 0, 0, canvas.width, canvas.height)
  photos.value.push(canvas.toDataURL('image/jpeg', 0.92))
  photoPositions.value.push({ x: 50, y: 50 })
  if (isComplete.value) {
    stopCamera()
    activeStep.value = 'result'
  }
}

function openPhotoPicker() {
  photoError.value = ''
  photoInput.value?.click()
}

async function addPhotoFromFile(event: Event) {
  const input = event.target as HTMLInputElement
  const file = input.files?.[0]
  input.value = ''
  if (!file || !selectedTemplate.value || photos.value.length >= slots.value) return

  const supportedTypes = ['image/jpeg', 'image/png', 'image/webp', 'image/gif', 'image/bmp']
  if (!supportedTypes.includes(file.type)) {
    photoError.value = 'Pilih foto berformat JPG, PNG, WebP, GIF, atau BMP.'
    return
  }
  if (file.size > 15 * 1024 * 1024) {
    photoError.value = 'Ukuran foto maksimal 15 MB.'
    return
  }

  const templateId = selectedTemplate.value.id
  const imageUrl = URL.createObjectURL(file)
  isLoadingPhoto.value = true
  photoError.value = ''
  try {
    const image = await loadImage(imageUrl)
    if (selectedTemplate.value?.id !== templateId || activeStep.value !== 'camera') return
    if (!image.naturalWidth || !image.naturalHeight) throw new Error('Foto tidak memiliki dimensi yang valid')

    const maxDimension = 1920
    const scale = Math.min(1, maxDimension / Math.max(image.naturalWidth, image.naturalHeight))
    const canvas = document.createElement('canvas')
    canvas.width = Math.round(image.naturalWidth * scale)
    canvas.height = Math.round(image.naturalHeight * scale)
    const context = canvas.getContext('2d')
    if (!context) throw new Error('Tidak dapat memproses foto')
    context.drawImage(image, 0, 0, canvas.width, canvas.height)
    photos.value.push(canvas.toDataURL('image/jpeg', 0.92))
    photoPositions.value.push({ x: 50, y: 50 })
    if (isComplete.value) {
      stopCamera()
      activeStep.value = 'result'
    }
  } catch {
    photoError.value = 'Foto tidak dapat dibuka. Coba pilih file gambar lain.'
  } finally {
    URL.revokeObjectURL(imageUrl)
    isLoadingPhoto.value = false
  }
}

async function deletePhoto(index: number) {
  photos.value.splice(index, 1)
  photoPositions.value.splice(index, 1)
  activeStep.value = 'camera'
  await nextTick()
  if (!stream.value) startCamera()
}

async function retakeAll() {
  photos.value = []
  photoPositions.value = []
  activeStep.value = 'camera'
  await nextTick()
  startCamera()
}

function backToTemplates() {
  stopCamera()
  photos.value = []
  photoPositions.value = []
  selectedTemplate.value = null
  activeStep.value = 'templates'
}

function photoPositionStyle(index: number) {
  const position = photoPositions.value[index] ?? { x: 50, y: 50 }
  return { objectPosition: `${position.x}% ${position.y}%` }
}

function stripHeight(slotCount: number) {
  return STRIP_PADDING * 2 + slotCount * PHOTO_FRAME_HEIGHT + (slotCount - 1) * STRIP_GAP + STRIP_FOOTER_HEIGHT
}

function stripPhotoStyle(index: number) {
  return {
    left: `${STRIP_PADDING / STRIP_WIDTH * 100}%`,
    top: `${(STRIP_PADDING + index * (PHOTO_FRAME_HEIGHT + STRIP_GAP)) / stripHeight(slots.value) * 100}%`,
    width: `${PHOTO_FRAME_WIDTH / STRIP_WIDTH * 100}%`,
    height: `${PHOTO_FRAME_HEIGHT / stripHeight(slots.value) * 100}%`,
  }
}

const stripBackgroundStyle = computed(() => ({
  aspectRatio: `${STRIP_WIDTH} / ${stripHeight(slots.value)}`,
  backgroundImage: `url("/images/photo-strip-${slots.value}.png")`,
}))

function startPhotoDrag(event: PointerEvent, index: number) {
  const image = event.currentTarget
  if (!(image instanceof HTMLImageElement) || !image.parentElement || !image.naturalWidth || !image.naturalHeight) return

  const frame = image.parentElement.getBoundingClientRect()
  const scale = Math.max(frame.width / image.naturalWidth, frame.height / image.naturalHeight)
  const position = photoPositions.value[index] ?? { x: 50, y: 50 }
  draggedPhoto.value = {
    index,
    pointerId: event.pointerId,
    startX: event.clientX,
    startY: event.clientY,
    startPositionX: position.x,
    startPositionY: position.y,
    overflowX: image.naturalWidth * scale - frame.width,
    overflowY: image.naturalHeight * scale - frame.height,
  }
  image.setPointerCapture(event.pointerId)
}

function movePhoto(event: PointerEvent, index: number) {
  const drag = draggedPhoto.value
  if (!drag || drag.index !== index || drag.pointerId !== event.pointerId) return

  photoPositions.value[index] = {
    x: drag.overflowX > 0
      ? Math.max(0, Math.min(100, drag.startPositionX - (event.clientX - drag.startX) / drag.overflowX * 100))
      : drag.startPositionX,
    y: drag.overflowY > 0
      ? Math.max(0, Math.min(100, drag.startPositionY - (event.clientY - drag.startY) / drag.overflowY * 100))
      : drag.startPositionY,
  }
}

function stopPhotoDrag(event: PointerEvent) {
  if (draggedPhoto.value?.pointerId === event.pointerId) draggedPhoto.value = null
}

function loadImage(src: string) {
  return new Promise<HTMLImageElement>((resolve, reject) => {
    const image = new Image()
    image.onload = () => resolve(image)
    image.onerror = reject
    image.src = src
  })
}

async function downloadStrip() {
  if (!selectedTemplate.value || !isComplete.value) return
  isDownloading.value = true
  try {
    const width = STRIP_WIDTH
    const height = stripHeight(slots.value)
    const canvas = document.createElement('canvas')
    canvas.width = width
    canvas.height = height
    const context = canvas.getContext('2d')
    if (!context) return

    const frameX = STRIP_PADDING
    const frameWidth = PHOTO_FRAME_WIDTH
    for (let index = 0; index < photos.value.length; index++) {
      const image = await loadImage(photos.value[index]!)
      const y = STRIP_PADDING + index * (PHOTO_FRAME_HEIGHT + STRIP_GAP)
      context.save()
      context.beginPath()
      context.rect(frameX, y, frameWidth, PHOTO_FRAME_HEIGHT)
      context.clip()
      const scale = Math.max(frameWidth / image.width, PHOTO_FRAME_HEIGHT / image.height)
      const drawWidth = image.width * scale
      const drawHeight = image.height * scale
      const position = photoPositions.value[index] ?? { x: 50, y: 50 }
      const offsetX = (drawWidth - frameWidth) * position.x / 100
      const offsetY = (drawHeight - PHOTO_FRAME_HEIGHT) * position.y / 100
      context.drawImage(image, frameX - offsetX, y - offsetY, drawWidth, drawHeight)
      context.restore()
    }

    const background = await loadImage(`/images/photo-strip-${slots.value}.png`)
    context.drawImage(background, 0, 0, width, height)

    const blob = await new Promise<Blob>((resolve, reject) => canvas.toBlob(result => result ? resolve(result) : reject(new Error('Tidak dapat membuat gambar')), 'image/png'))
    const link = document.createElement('a')
    link.href = URL.createObjectURL(blob)
    link.download = 'photo-booth-tius-hania.png'
    link.click()
    URL.revokeObjectURL(link.href)
  } catch {
    cameraError.value = 'Strip foto belum bisa disimpan. Silakan coba sekali lagi.'
  } finally {
    isDownloading.value = false
  }
}
</script>

<template>
  <main class="booth-page">
    <header class="booth-header">
      <NuxtLink to="/" class="back-link"><ArrowLeft :size="18" /> Kembali ke undangan</NuxtLink>
      <div class="brand-mark">T <span>&</span> H</div>
    </header>

    <section class="booth-main">
      <template v-if="activeStep === 'templates'">
        <div class="intro">
          <p class="eyebrow">The Wedding of Tius & Hania</p>
          <h1>Photo <em>Booth</em></h1>
          <p class="intro-copy">Pilih strip favoritmu, abadikan momen, lalu bawa pulang kenangannya.</p>
        </div>
        <div class="template-grid">
          <button v-for="template in templates" :key="template.id" class="template-card" @click="selectTemplate(template)">
            <span class="template-preview" :class="`slots-${template.slots}`">
              <span v-for="slot in template.slots" :key="slot" class="preview-frame"><Camera :size="18" /></span>
              <span class="preview-names">Tius & Hania</span>
            </span>
            <span class="template-title">{{ template.name }}</span>
            <span class="template-subtitle">{{ template.subtitle }}</span>
            <span class="choose-link">Pilih template <span>→</span></span>
          </button>
        </div>
        <p class="privacy-note">Foto hanya diproses di perangkatmu dan tidak diunggah ke server.</p>
      </template>

      <template v-else-if="activeStep === 'camera'">
        <div class="camera-heading">
          <button class="text-back" @click="backToTemplates"><ChevronLeft :size="18" /> Ganti template</button>
          <p class="eyebrow">{{ selectedTemplate?.name }}</p>
          <h1>Siap untuk <em>bergaya?</em></h1>
          <p class="intro-copy">Foto {{ Math.min(photos.length + 1, slots) }} dari {{ slots }}. Ambil dengan kamera atau pilih foto dari perangkat.</p>
        </div>
        <div class="camera-layout">
          <div class="camera-stage">
            <video ref="video" autoplay playsinline muted :class="{ mirrored: facingMode === 'user' }" />
            <div v-if="isStarting" class="camera-overlay"><span class="spinner" />Membuka kamera…</div>
            <div v-else-if="cameraError" class="camera-overlay camera-error"><Camera :size="28" /><span>{{ cameraError }}</span><button class="small-action" @click="startCamera">Coba lagi</button></div>
            <div v-else-if="!stream" class="camera-overlay"><Camera :size="28" /><span>Kamera siap saat kamu mengizinkan akses.</span><button class="small-action" @click="startCamera">Buka kamera</button></div>
            <span class="live-tag"><i /> LIVE</span>
          </div>
          <div class="capture-panel">
            <div class="progress-label"><span>Foto yang diambil</span><b>{{ photos.length }} / {{ slots }}</b></div>
            <div class="slot-list">
              <div v-for="index in slots" :key="index" class="slot-item" :class="{ filled: photos[index - 1] }">
                <img v-if="photos[index - 1]" :src="photos[index - 1]" :alt="`Foto ${index}`" />
                <span v-else class="empty-slot">{{ String(index).padStart(2, '0') }}</span>
                <span class="slot-name">Foto {{ index }}</span>
                <button v-if="photos[index - 1]" class="remove-photo" :aria-label="`Hapus foto ${index}`" @click="deletePhoto(index - 1)"><X :size="15" /></button>
              </div>
            </div>
            <div class="capture-controls">
              <button class="flip-button" aria-label="Ganti kamera depan atau belakang" title="Ganti kamera depan / belakang" @click="switchCamera"><RotateCw :size="20" /></button>
              <button class="shutter" aria-label="Ambil foto" :disabled="!stream || photos.length >= slots" @click="capturePhoto"><span /></button>
              <span class="control-spacer" />
            </div>
            <p class="camera-hint">Kamera {{ facingMode === 'user' ? 'depan' : 'belakang' }} · Foto tersimpan di perangkat ini</p>
            <input ref="photoInput" class="photo-input" type="file" accept="image/jpeg,image/png,image/webp,image/gif,image/bmp" @change="addPhotoFromFile">
            <button class="upload-button" :disabled="isLoadingPhoto || photos.length >= slots" @click="openPhotoPicker">
              <Upload :size="16" />{{ isLoadingPhoto ? 'Memproses foto…' : 'Pilih foto dari perangkat' }}
            </button>
            <p v-if="photoError" class="photo-error">{{ photoError }}</p>
            <button v-if="isComplete" class="primary-button" @click="stopCamera(); activeStep = 'result'"><Check :size="17" /> Lihat hasil</button>
          </div>
        </div>
      </template>

      <template v-else>
        <div class="camera-heading result-heading">
          <p class="eyebrow">Momenmu siap dibawa pulang</p>
          <h1>Kenangan <em>manis</em></h1>
          <p class="intro-copy">Geser foto di dalam bingkai untuk mengatur posisinya. Setelah pas, simpan strip ke perangkatmu.</p>
        </div>
        <div class="result-layout">
          <div class="strip-preview" :style="stripBackgroundStyle">
            <div v-for="(photo, index) in photos" :key="index" class="strip-photo" :class="{ dragging: draggedPhoto?.index === index }" :style="stripPhotoStyle(index)">
              <img
                :src="photo"
                :alt="`Hasil foto ${index + 1} — geser untuk mengatur posisi`"
                :style="photoPositionStyle(index)"
                @pointerdown="startPhotoDrag($event, index)"
                @pointermove="movePhoto($event, index)"
                @pointerup="stopPhotoDrag"
                @pointercancel="stopPhotoDrag"
              />
              <button class="remove-photo" :aria-label="`Hapus foto ${index + 1}`" @click="deletePhoto(index)"><Trash2 :size="15" /></button>
            </div>
          </div>
          <div class="result-actions">
            <p class="eyebrow">{{ selectedTemplate?.name }}</p>
            <h2>Simpan senyummu.</h2>
            <p>Strip foto akan disimpan sebagai satu gambar PNG beresolusi tinggi.</p>
            <button class="primary-button" :disabled="!isComplete || isDownloading" @click="downloadStrip"><Download :size="18" />{{ isDownloading ? 'Menyiapkan…' : 'Simpan foto' }}</button>
            <button class="secondary-button" @click="retakeAll"><RefreshCw :size="16" /> Ambil ulang semua foto</button>
            <button class="text-back result-back" @click="backToTemplates">Pilih template lain</button>
            <p v-if="cameraError" class="download-error">{{ cameraError }}</p>
          </div>
        </div>
      </template>
    </section>
    <footer class="booth-footer">Dibuat dengan cinta <span>♥</span> Tius & Hania · 2026</footer>
  </main>
</template>

<style scoped>
.booth-page{min-height:100vh;background:radial-gradient(ellipse at 50% 2%,#fffaf2 0,#f7f0e7 48%,#eee3d6 100%);color:#241916;padding:0 6vw;display:flex;flex-direction:column}.booth-header{height:82px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #ddcfbd}.back-link,.text-back{display:inline-flex;align-items:center;gap:8px;color:#5f5148;text-decoration:none;font-size:.84rem}.back-link:hover,.text-back:hover{color:#a51d2d}.brand-mark{font-family:'Cormorant Garamond',serif;font-size:1.35rem;font-weight:700;letter-spacing:.06em}.brand-mark span{color:#a51d2d;font-style:italic}.booth-main{width:min(1100px,100%);margin:0 auto;flex:1;padding:62px 0 76px}.intro,.camera-heading{text-align:center}.eyebrow{text-transform:uppercase;letter-spacing:.3em;font-size:.68rem;font-weight:700;color:#a51d2d;margin:0 0 13px}.intro h1,.camera-heading h1{font-family:'Cormorant Garamond',serif;font-size:clamp(3.5rem,8vw,5.8rem);font-weight:500;line-height:.92;margin:0}.intro h1 em,.camera-heading h1 em{color:#a51d2d;font-weight:500}.intro-copy{max-width:510px;margin:17px auto 0;color:#74665b;font-size:.96rem;line-height:1.7}.template-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:25px;margin-top:55px}.template-card{background:#fffdf9;border:1px solid #e6d9c9;padding:22px 22px 24px;text-align:left;color:inherit;cursor:pointer;box-shadow:0 12px 35px #3d251008;transition:transform .25s,border-color .25s,box-shadow .25s}.template-card:hover{transform:translateY(-6px);border-color:#cdb58d;box-shadow:0 18px 40px #3d251018}.template-preview{min-height:245px;background:#f3eadc;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;padding:17px;position:relative;overflow:hidden}.template-preview:before,.template-preview:after{content:'';position:absolute;width:130px;height:130px;border:1px solid #cdb58d55;border-radius:50%}.template-preview:before{top:-89px;left:-50px}.template-preview:after{right:-75px;bottom:-90px}.preview-frame{width:76%;height:83px;background:linear-gradient(135deg,#d2bfa7,#efe4d5);border:2px solid #cdb58d;display:grid;place-items:center;color:#a51d2d;position:relative}.slots-1 .preview-frame{height:154px;width:84%}.slots-2 .preview-frame{height:82px}.slots-3 .preview-frame{height:62px}.preview-names{color:#8d2330;font-family:'Cormorant Garamond',serif;font-size:1rem;font-style:italic;margin-top:3px}.template-title{font-family:'Cormorant Garamond',serif;font-size:1.7rem;font-weight:600;display:block;margin:18px 0 3px}.template-subtitle{font-size:.79rem;color:#786a5f}.choose-link{display:flex;justify-content:space-between;align-items:center;color:#a51d2d;font-size:.8rem;font-weight:600;margin-top:20px;padding-top:15px;border-top:1px solid #eee4d8}.choose-link span{font-size:1.2rem}.privacy-note{text-align:center;font-size:.75rem;color:#867a70;margin:30px 0 0}.camera-heading{position:relative;margin-bottom:33px}.camera-heading .eyebrow{margin-top:4px}.camera-heading h1{font-size:clamp(2.8rem,6vw,4.4rem)}.camera-heading .intro-copy{margin-top:10px}.text-back{border:0;background:transparent;padding:8px 0;cursor:pointer}.camera-heading>.text-back{position:absolute;left:0;top:0}.camera-layout{display:grid;grid-template-columns:minmax(0,1.35fr) minmax(290px,.75fr);gap:26px;align-items:stretch}.camera-stage{position:relative;min-height:490px;background:#201a17;overflow:hidden;display:grid;place-items:center}.camera-stage video{width:100%;height:100%;position:absolute;inset:0;object-fit:cover}.camera-stage video.mirrored{transform:scaleX(-1)}.camera-overlay{position:absolute;inset:0;background:#201a17;color:#f6f0e7;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:15px;text-align:center;padding:35px;font-size:.9rem;line-height:1.55}.camera-error{background:#2c1b1a}.spinner{width:28px;height:28px;border:2px solid #ffffff44;border-top-color:#cdb58d;border-radius:50%;animation:spin .8s linear infinite}@keyframes spin{to{transform:rotate(360deg)}}.small-action{background:transparent;border:1px solid #cdb58d;color:#f6f0e7;padding:10px 16px;cursor:pointer}.live-tag{position:absolute;top:18px;left:18px;color:white;font-size:.65rem;letter-spacing:.14em;background:#17110f99;padding:7px 9px}.live-tag i{display:inline-block;width:6px;height:6px;border-radius:100%;background:#d73441;margin-right:6px}.capture-panel{background:#fffdf9;border:1px solid #e6d9c9;padding:24px;display:flex;flex-direction:column}.progress-label{display:flex;justify-content:space-between;font-size:.8rem;color:#716459}.progress-label b{color:#a51d2d}.slot-list{display:grid;gap:10px;margin:17px 0 auto}.slot-item{height:76px;display:flex;align-items:center;gap:12px;background:#f7f0e7;padding:7px 10px;position:relative}.slot-item img{width:66px;height:62px;object-fit:cover}.empty-slot{width:66px;height:62px;background:#ece0d0;display:grid;place-items:center;color:#ab9a87;font-family:'Cormorant Garamond',serif;font-size:1.4rem}.slot-name{font-size:.82rem;color:#5f5148}.slot-item.filled .slot-name{color:#a51d2d}.remove-photo{position:absolute;right:7px;top:7px;width:27px;height:27px;border:0;border-radius:50%;background:#241916bb;color:white;display:grid;place-items:center;cursor:pointer}.capture-controls{display:flex;align-items:center;justify-content:center;gap:24px;margin:26px 0 11px}.flip-button{border:1px solid #d8caba;background:white;color:#54463e;width:42px;height:42px;border-radius:50%;display:grid;place-items:center;cursor:pointer}.shutter{width:66px;height:66px;border:2px solid #a51d2d;border-radius:50%;background:white;display:grid;place-items:center;cursor:pointer}.shutter span{width:50px;height:50px;background:#a51d2d;border-radius:50%;transition:transform .18s}.shutter:hover span{transform:scale(.88)}.shutter:disabled{opacity:.35;cursor:not-allowed}.control-spacer{width:42px}.camera-hint{text-align:center;font-size:.68rem;color:#96877b;margin:0 0 14px}.primary-button,.secondary-button{min-height:48px;padding:12px 18px;display:flex;justify-content:center;align-items:center;gap:9px;cursor:pointer;font-weight:600}.primary-button{border:0;background:#a51d2d;color:white}.primary-button:disabled{opacity:.6;cursor:wait}.secondary-button{border:1px solid #d8caba;background:transparent;color:#56483f}.result-heading{margin-bottom:32px}.result-layout{display:grid;grid-template-columns:minmax(300px,430px) minmax(250px,1fr);gap:70px;align-items:center;justify-content:center;width:min(820px,100%);margin:auto}.strip-preview{padding:22px;background:#f9f4ec;border:2px solid #cdb58d;box-shadow:0 20px 50px #3b24151c}.strip-photo{height:210px;position:relative;margin-bottom:10px;overflow:hidden}.strip-photo img{width:100%;height:100%;object-fit:cover}.strip-footer{height:106px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;color:#a51d2d;font-size:.57rem;letter-spacing:.2em}.strip-footer strong{font-family:'Cormorant Garamond',serif;color:#241916;font-weight:600;font-size:2.05rem;letter-spacing:0}.strip-footer small{color:#766658;font-size:.54rem;letter-spacing:.16em}.result-actions h2{font-family:'Cormorant Garamond',serif;font-size:2.8rem;font-weight:500;margin:0 0 6px}.result-actions>p:not(.eyebrow):not(.download-error){color:#786a5f;line-height:1.7;font-size:.9rem;margin:0 0 25px}.result-actions .primary-button,.result-actions .secondary-button{width:100%;margin-top:11px}.result-back{margin:15px auto 0}.download-error{color:#a51d2d;font-size:.78rem}.booth-footer{text-align:center;border-top:1px solid #ddcfbd;padding:23px 0;color:#85786e;font-size:.73rem}.booth-footer span{color:#a51d2d;margin:0 4px}@media(max-width:800px){.booth-page{padding:0 22px}.booth-main{padding:45px 0 55px}.template-grid{gap:14px}.template-card{padding:14px}.template-preview{min-height:210px}.camera-heading>.text-back{position:static;display:flex;width:max-content;margin:0 auto 22px}.camera-layout{grid-template-columns:1fr}.camera-stage{min-height:min(65vh,580px)}.capture-panel{min-height:275px}.slot-list{grid-template-columns:repeat(auto-fit,minmax(100px,1fr))}.slot-item{height:65px;padding:5px}.slot-item img,.empty-slot{width:52px;height:53px}.result-layout{gap:35px;grid-template-columns:minmax(260px,390px) minmax(230px,1fr)}}@media(max-width:560px){.booth-header{height:68px}.back-link{font-size:.74rem}.booth-main{padding-top:37px}.intro h1{font-size:3.7rem}.template-grid{grid-template-columns:1fr;gap:15px;margin-top:32px}.template-card{display:grid;grid-template-columns:112px 1fr;grid-template-rows:auto auto 1fr;column-gap:15px;align-items:center;padding:13px}.template-preview{grid-row:1 / 4;min-height:156px;padding:10px;gap:5px}.preview-frame{width:84%;height:41px}.slots-1 .preview-frame{height:85px}.slots-2 .preview-frame{height:42px}.slots-3 .preview-frame{height:32px}.preview-names{font-size:.7rem}.template-title{font-size:1.4rem;margin:0;align-self:end}.template-subtitle{font-size:.68rem;align-self:start}.choose-link{margin-top:10px;padding-top:8px;font-size:.72rem}.privacy-note{margin-top:22px}.camera-heading h1{font-size:2.9rem}.camera-heading .intro-copy{font-size:.86rem}.camera-stage{min-height:55vh;max-height:590px}.capture-panel{padding:17px}.slot-list{grid-template-columns:repeat(3,minmax(0,1fr))}.slot-item{height:auto;min-height:105px;display:flex;flex-direction:column;justify-content:center;gap:5px;padding:8px}.slot-item img,.empty-slot{width:100%;height:66px}.slot-name{font-size:.69rem}.remove-photo{width:24px;height:24px}.result-layout{grid-template-columns:minmax(0,350px);gap:28px}.strip-preview{padding:14px}.strip-photo{height:180px}.strip-footer{height:92px}.result-actions h2{font-size:2.4rem}.booth-footer{font-size:.66rem}}@media(max-width:370px){.booth-page{padding:0 15px}.template-card{grid-template-columns:95px 1fr}.template-preview{min-height:145px}.slot-list{gap:5px}.slot-item{padding:5px}}
</style>

<style scoped>
.photo-input{display:none}.upload-button{display:flex;align-items:center;justify-content:center;gap:8px;width:100%;margin-top:14px;padding:12px 16px;border:1px solid #cdb58d;background:#fffdf9;color:#5f5148;font:inherit;font-size:.82rem;cursor:pointer;transition:background .2s,border-color .2s}.upload-button:hover:not(:disabled){background:#f6f0e7;border-color:#a51d2d}.upload-button:disabled{opacity:.55;cursor:not-allowed}.photo-error{margin:10px 0 0;color:#a51d2d;font-size:.78rem;line-height:1.5}
</style>

<style scoped>
.strip-photo img{cursor:grab;touch-action:none;user-select:none;-webkit-user-drag:none}.strip-photo.dragging img{cursor:grabbing}
</style>

<style scoped>
.camera-stage{min-height:0;aspect-ratio:780 / 610}.strip-photo{height:auto;aspect-ratio:780 / 610}
</style>

<style scoped>
.strip-preview{position:relative;width:100%;padding:0;aspect-ratio:auto;background-size:100% 100%;border:0;box-shadow:0 20px 50px #3b24151c}.strip-photo{position:absolute;height:auto;margin:0}.strip-photo img{width:100%;height:100%;object-fit:cover}
</style>
