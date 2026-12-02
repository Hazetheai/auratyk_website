<template>
  <section
    class="contact main__content contact-v3 position-relative z-index-1 margin-bottom-xl"
  >
    <div class="max-width-xs margin-bottom-lg">
      <div class="text-component">
        <h1 class="main__content-heading">Collaborations &amp; Commissions</h1>
        <p class="main__content-intro max-width-xxs">
          Looking to collaborate on a project or commission a piece? I'm open to
          all kinds of possibilities - music videos &amp; visualisers,
          interactive installations, tracks etc.
          <br />
          <br />
          Please send me a message with the details and I'll get back to you as
          soon as I can!
        </p>
      </div>
    </div>

    <div class="max-width-adaptive-md margin-bottom-lg">
      <div class="grid gap-lg">
        <div class="col-6@md">
          <dl class="details-list details-list--rows">
            <div class="details-list__item padding-y-md">
              <dt class="font-bold margin-bottom-xxs">What I can offer</dt>
              <dd class="line-height-md">
                <p>Composition</p>
                <p>Sound Design</p>
                <p>Music Production</p>
                <p>Music Videos / Visualisers</p>
                <p>Developing interactive installations</p>
                <p>Audio for Games / Film / VR/AR</p>
              </dd>
            </div>

            <div class="details-list__item padding-y-md">
              <dt class="font-bold margin-bottom-xxs">Email</dt>
              <dd>
                <span
                  class="link email-copy"
                  @click="copyEmail('info@auratyk.com')"
                  title="Click to copy"
                  >Copy email address</span
                >
                <span v-if="copied" class="text-xs color-contrast-medium"
                  >Copied!</span
                >
              </dd>
            </div>
          </dl>
        </div>

        <div class="col-6@md">
          <form @submit.prevent>
            <div class="margin-bottom-sm">
              <label class="form-label margin-bottom-xxs" for="contactName"
                >Name</label
              >
              <input
                id="contactName"
                v-model="form.name"
                class="form-control width-100%"
                type="text"
                name="contactName"
                required
              />
            </div>

            <div class="margin-bottom-sm">
              <label class="form-label margin-bottom-xxs" for="contactEmail"
                >Email</label
              >
              <input
                id="contactEmail"
                v-model="form.email"
                required
                inputmode="email"
                pattern="[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,4}$"
                class="form-control width-100%"
                type="email"
                name="contactEmail"
              />
            </div>

            <div class="margin-bottom-sm">
              <label class="form-label margin-bottom-xxs" for="contactMessage"
                >Message</label
              >
              <textarea
                id="contactMessage"
                v-model="form.message"
                class="form-control width-100%"
                rows="5"
                name="contactMessage"
                required
              ></textarea>
            </div>

            <div class="text-right">
              <p
                v-if="this.form.success"
                role="alert"
                class="bg-accent-light bg-opacity-20% text-sm text-left padding-xs radius-md margin-y-xs"
              >
                <strong>Success!</strong> I'll get back to you as soon as I can!
              </p>
              <button
                class="btn btn--primary form-submit-btn"
                @click="fetchSomething()"
              >
                <span v-if="this.form.loading"> <LoadingIcon /></span>
                <span :class="this.form.loading ? 'loading' : ''">Submit</span>
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import LoadingIcon from '../elements/LoadingIcon.vue'

export default {
  components: { LoadingIcon },
  data() {
    return {
      copied: false,
      form: {
        name: '',
        email: '',
        message: '',
        success: undefined,
        loading: false,
      },
    }
  },

  methods: {
    async copyEmail(email) {
      try {
        await navigator.clipboard.writeText(email)
        this.copied = true
        setTimeout(() => {
          this.copied = false
        }, 2000)
      } catch {
        const input = document.createElement('input')
        input.value = email
        document.body.appendChild(input)
        input.select()
        document.execCommand('copy')
        document.body.removeChild(input)
        this.copied = true
        setTimeout(() => {
          this.copied = false
        }, 2000)
      }
    },
    async fetchSomething() {
      this.form.loading = true
      const { name, email, message } = this.form

      if (!name || !email || !message) {
        this.form.loading = false

        return
      }
      const res = await this.$axios.$post(
        'https://api.staticforms.xyz/submit',
        {
          name,
          email,
          subject: 'Collaboration Enquiry - Auratyk Website',
          honeypot: '', // if any value received in this field, form submission will be ignored.
          message,
          replyTo: '@', // this will set replyTo of email to email address entered in the form
          accessKey: this.$config.staticForms, // get your access key from https://www.staticforms.xyz
        }
      )

      this.form.loading = false

      if (res && res.message === 'Email Sent' && res.success) {
        this.form.success = true

        this.$logsnag.publish({
          project: 'auratyk_website',
          channel: 'main',
          event: `${this.form.name} sent a collaboration enquiry`,
          icon: '🤝',
          notify: true,
        })
      }
      this.form.email = ''
      this.form.name = ''
      this.form.message = ''
    },
  },
}
</script>

<style lang="scss">
.email-copy {
  cursor: pointer;
}
.form-submit-btn {
  & .loading {
    opacity: 0;
  }
}
</style>
