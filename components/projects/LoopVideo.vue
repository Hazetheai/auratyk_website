<template>
  <figure class="loop-video" :style="{ aspectRatio: ratio }">
    <video
      ref="video"
      :src="loaded ? src : null"
      :poster="poster"
      :aria-label="label"
      :muted.prop="!soundOn"
      loop
      playsinline
      preload="none"
      @click="togglePlay"
      @play="playing = true"
      @pause="playing = false"
      @timeupdate="onTime"
    ></video>

    <div class="loop-video__bar" aria-hidden="true">
      <span :style="{ transform: `scaleX(${progress})` }"></span>
    </div>

    <div class="loop-video__controls">
      <button
        type="button"
        class="loop-video__btn"
        :aria-label="playing ? `Pause ${label}` : `Play ${label}`"
        @click="togglePlay"
      >
        [ {{ playing ? 'pause' : 'play' }} ]
      </button>
      <button
        type="button"
        class="loop-video__btn"
        :class="{ 'is-on': soundOn }"
        :aria-pressed="soundOn ? 'true' : 'false'"
        :aria-label="`Sound for ${label}`"
        @click="toggleSound"
      >
        [ sound {{ soundOn ? 'on' : 'off' }} ]
      </button>
    </div>
  </figure>
</template>

<script>
// A looping chapter video: loads when it comes near the viewport, plays muted
// while it's on screen, pauses when it leaves. Sound is opt-in, and turning it
// on for one video mutes the others. No autoplay with reduced motion.
const SOUND_EVENT = 'loop-video:sound'

export default {
  name: 'LoopVideo',
  props: {
    src: { type: String, required: true },
    poster: { type: String, default: null },
    label: { type: String, required: true },
    ratio: { type: String, default: '9 / 16' },
  },
  data() {
    return {
      loaded: false,
      playing: false,
      soundOn: false,
      progress: 0,
      visible: false,
      userPaused: false,
      autoplay: true,
    }
  },
  mounted() {
    this.autoplay = !window.matchMedia('(prefers-reduced-motion: reduce)')
      .matches
    window.addEventListener(SOUND_EVENT, this.onOtherSound)
    // Load early (one screen ahead); play only when mostly in view.
    this.loadObs = new IntersectionObserver(
      ([e]) => {
        if (e.isIntersecting) {
          this.loaded = true
          this.loadObs.disconnect()
        }
      },
      { rootMargin: '100% 0px' }
    )
    this.playObs = new IntersectionObserver(
      ([e]) => {
        this.visible = e.intersectionRatio >= 0.4
        if (this.visible) {
          if (this.autoplay && !this.userPaused) this.play()
        } else {
          this.$refs.video.pause()
        }
      },
      { threshold: [0, 0.4] }
    )
    this.loadObs.observe(this.$el)
    this.playObs.observe(this.$el)
  },
  beforeDestroy() {
    window.removeEventListener(SOUND_EVENT, this.onOtherSound)
    this.loadObs?.disconnect()
    this.playObs?.disconnect()
    this.$refs.video?.pause()
  },
  methods: {
    play() {
      this.loaded = true
      this.$nextTick(() => {
        const p = this.$refs.video.play()
        // Autoplay can be refused (e.g. low-power mode); the play button stays.
        if (p && p.catch) p.catch(() => {})
      })
    },
    togglePlay() {
      if (this.playing) {
        this.userPaused = true
        this.$refs.video.pause()
      } else {
        this.userPaused = false
        this.play()
      }
    },
    toggleSound() {
      this.soundOn = !this.soundOn
      if (this.soundOn) {
        window.dispatchEvent(
          new CustomEvent(SOUND_EVENT, { detail: this._uid })
        )
        this.userPaused = false
        this.play()
      }
    },
    onOtherSound(e) {
      if (e.detail !== this._uid) this.soundOn = false
    },
    onTime() {
      const v = this.$refs.video
      this.progress = v.duration ? v.currentTime / v.duration : 0
    },
  },
}
</script>

<style lang="scss" scoped>
.loop-video {
  position: relative;
  margin: 0;
  background: #000;
  overflow: hidden;
  // A thin frame so the video's edge reads against the dark page.
  box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.18);
  video {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    cursor: pointer;
  }
}
.loop-video__bar {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 2px;
  background: rgba(255, 255, 255, 0.12);
  span {
    display: block;
    height: 100%;
    background: var(--color-contrast-high);
    transform-origin: 0 50%;
  }
}
.loop-video__controls {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 2px;
  display: flex;
  justify-content: space-between;
  padding: var(--space-xs);
  background: linear-gradient(to top, rgba(0, 0, 0, 0.55), transparent);
  pointer-events: none;
}
.loop-video__btn {
  pointer-events: auto;
  padding: var(--space-xxs) var(--space-xxxs);
  border: 0;
  background: none;
  font-family: var(--font-secondary);
  font-size: 0.8rem;
  letter-spacing: 0.02em;
  color: rgba(255, 255, 255, 0.75);
  cursor: pointer;
  &:hover,
  &:focus-visible,
  &.is-on {
    color: #fff;
  }
}
</style>
