<template>
  <ProjectComponent v-if="project" class="rl-page" :project="project">
    <template #body>
      <RememberingLinnBody />
    </template>
  </ProjectComponent>
  <div v-else>Project not found</div>
</template>

<script>
// Hard-coded page (Jake, Dec 2026): the five chapters each get their own
// section with the real video, laid out like the 2026 portfolio. The header,
// performances, links and Details still come from Notion; the Notion page
// body is NOT used here. Text lives in components/projects/RememberingLinnBody.vue.
import ProjectComponent from '@/components/blocks/ProjectComponent.vue'
import RememberingLinnBody from '@/components/projects/RememberingLinnBody.vue'
import getSiteMeta from '@/assets/js/utils/getSiteMeta'
import projectsData from '@/content/notion/projects.json'

const SLUG = 'remembering-linn'

export default {
  components: { ProjectComponent, RememberingLinnBody },
  layout() {
    return 'main'
  },
  asyncData() {
    const project =
      (projectsData.items || []).find((p) => p.slug === SLUG) || null
    return { project, title: project?.title || 'Project Not Found' }
  },
  head() {
    return {
      title: `Auratyk | ${this.title}`,
      meta: [...this.meta],
      link: [
        {
          hid: 'canonical',
          rel: 'canonical',
          href: `${this.$config.baseUrl}${this.$route.path}`,
        },
      ],
    }
  },
  computed: {
    meta() {
      return getSiteMeta({
        type: 'website',
        title: this.title,
        url: `${this.$config.baseUrl}${this.$route.path}`,
      })
    },
  },
}
</script>

<style lang="scss">
// The cover here is a short five-panel strip, so the usual gap below a cover
// (sized for tall 16:9 covers) reads as empty space. Tighten it on this page.
.rl-page .page-cover-wrapper + .main__content {
  padding-top: var(--space-xl);
}
</style>
