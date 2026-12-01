<template>
  <div class="rl margin-top-lg" data-lightbox>
    <!-- Opening: what a thin place is, and a map of the five chapters. -->
    <section class="rl__intro">
      <div class="rl__intro-text">
        <p class="rl__lede">
          Inspired by the Irish concept of thin places, where the boundary
          between worlds grows delicate, Remembering Linn explores public spaces
          in and around Berlin as sites of memory, reverence, and emotional
          residue.
        </p>
        <p>
          Growing up in Ireland, with its deep roots in mythology and sacred
          sites, I was often struck by locations that felt as if they blurred
          the veil between realities. This work translates that sensibility into
          a visual language rooted in Berlin's overlooked or quietly charged
          spaces.
        </p>
        <p class="rl__hint">
          Each chapter has its own score. The videos start muted: turn the sound
          on to hear it.
        </p>
      </div>
      <nav class="rl__index" aria-label="Chapters">
        <p class="rl__label">Chapters</p>
        <ol>
          <li v-for="c in chapters" :key="c.id">
            <a :href="`#${c.id}`" class="rl__index-link">
              <span class="rl__num">{{ c.num }}</span>
              <span>{{ c.title }}</span>
              <span class="rl__index-place">{{ c.place }}</span>
            </a>
          </li>
        </ol>
      </nav>
    </section>

    <!-- The five chapters, each with its video, alternating sides. -->
    <article
      v-for="(c, i) in chapters"
      :id="c.id"
      :key="c.id"
      class="rl-chapter"
      :class="{ 'rl-chapter--flip': i % 2 === 1 }"
    >
      <header class="rl-chapter__head">
        <p class="rl-chapter__num">pt. {{ c.num }}</p>
        <h2 class="rl-chapter__title">{{ c.title }}</h2>
        <p class="rl-chapter__meta">
          {{ c.season }} · {{ c.capture }} · {{ c.place }}
        </p>
        <p class="rl-chapter__lead">{{ c.lead }}</p>
      </header>

      <div class="rl-chapter__video">
        <LoopVideo
          :src="`/video/remembering-linn/${c.video}.mp4`"
          :poster="`${IMG}/${c.video}-poster.jpg`"
          :label="`Remembering Linn pt. ${c.num}, ${c.title}`"
        />
      </div>

      <!-- The real place, before it became a point cloud. -->
      <figure class="rl-chapter__still rl-chapter__place">
        <img
          :src="`${IMG}/rl-${i + 1}-place-sm.jpg`"
          :data-full="`${IMG}/rl-${i + 1}-place.jpg`"
          :alt="`The place: ${c.placeLong}`"
          :style="{ objectPosition: c.placePos || '50% 50%' }"
          loading="lazy"
        />
        <figcaption>The place: {{ c.placeLong }}</figcaption>
      </figure>

      <p class="rl-chapter__text">{{ c.process }}</p>

      <div class="rl-chapter__stills">
        <figure v-for="s in c.stills" :key="s">
          <img
            :src="`${IMG}/${s}-sm.jpg`"
            :data-full="`${IMG}/${s}.jpg`"
            :alt="`${c.title}, ${c.place}. Still from pt. ${c.num}`"
            loading="lazy"
          />
        </figure>
      </div>
    </article>

    <!-- Closing: what it adds up to, how it was made, and the name. -->
    <section class="rl__outro">
      <p class="rl__lede rl__reflection">
        Presented as a series of short videos, Remembering Linn invites the
        viewer into fleeting scenes that feel both familiar and spectral. The
        work resonates with themes of wonder, loneliness, and otherworldly
        proximity, creating a personal mythology tied to Berlin's geography. It
        is an attempt to visualise that almost-tangible breath of presence: what
        might be just on the other side.
      </p>

      <div class="rl__cols">
        <div>
          <h3 class="rl__label">Capturing them</h3>
          <p>
            Using only my phone, I captured videos or LiDAR scans of chosen
            locations, later processed into point clouds or gaussian splats via
            photogrammetry techniques.
          </p>
          <p>
            These spaces were stylised with a nocturnal palette to reflect the
            time when the veil feels thinnest. Each video is a single unbroken
            shot, forming a looping dreamlike recollection. While designed with
            social media in mind, they resist conventional pacing to instead
            evoke memories of gentle haunting.
          </p>
        </div>
        <div>
          <h3 class="rl__label">The music</h3>
          <p>
            I composed a new piece for each chapter, employing both sound design
            and Foley techniques, along with more traditional musical
            conventions.
          </p>
          <p>
            Often the music and the visuals were created simultaneously, which
            allowed both of them to fit each other in a unique and special way.
          </p>
        </div>
        <div>
          <h3 class="rl__label">One name, three things</h3>
          <p>
            <a
              class="link"
              href="https://auratyk.bandcamp.com/track/remember-linn"
              target="_blank"
              rel="noopener"
              >Remember Linn</a
            >
            began as a title. When I first arrived in Berlin, I started making
            music again after a long, difficult stretch in Montreal when I
            hadn't played at all. I was thinking about how I was trying to
            remember to play music again, but Berlin was on my mind too, so the
            name is a play on the two together. It's also a nod to one of my
            favourite artists, a couple of whose tracks end in "Linn".
          </p>
          <p>
            Since then, the name has also come to represent the live set and
            this video series, which came about after I had made the city my
            home. These spaces started to intertwine with my memories of the
            place: thus, Remembering Linn.
          </p>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
// Remembering Linn, laid out like the 2026 portfolio: an opening, then each of
// the five chapters with its own video, stills and text, then the closing.
// Text is Jake's, from profile/portfolio-2026/index.html and the Notion page.
// Videos: static/video/remembering-linn/ (720x1280, 30 fps, from
// A-V_Projects/Remembering Linn/*). Stills and posters:
// static/images/projects/remembering-linn/ (<name>.jpg full, <name>-sm.jpg page).
import LoopVideo from '@/components/projects/LoopVideo.vue'

const CHAPTERS = [
  {
    id: 'heides-grove',
    num: 'i',
    title: 'Heides Grove',
    season: 'Spring 2023',
    capture: 'Video capture',
    place: 'Hasenheide',
    placeLong: 'Hasenheide, Neukölln',
    video: 'rl-1-heides-grove',
    stills: ['rl-1-a', 'rl-1-b', 'rl-1-c'],
    lead: 'I visited this often after moving to a new part of the city and it was here the concept of thin places first became apparent to me.',
    process:
      'Captured a little after sunrise. I took several rounds of the full space, some of individual benches and particularly focused on the centre monument, so that I could stitch all the elements together with higher detail.',
  },
  {
    id: 'reuters-garten',
    num: 'ii',
    title: 'Reuters Garten',
    season: 'Spring 2023',
    capture: 'Video capture',
    place: 'Reuterplatz',
    placeLong: 'Reuterplatz, Neukölln',
    video: 'rl-2-reuters-garten',
    stills: ['rl-2-a', 'rl-2-b', 'rl-2-c'],
    lead: "The park itself already feels like it's telling a story. This led me to decorate it with my interpretation of its tale.",
    process:
      'Captured in the afternoon, while others milled about, the final result is what I imagine happens when no one stirs.',
  },
  {
    id: 'unterwelten',
    num: 'iii',
    title: 'Unterwelten',
    season: 'Autumn 2023',
    capture: 'LiDAR capture',
    place: 'U8',
    placeLong: 'a U8 carriage',
    placePos: '50% 45%',
    video: 'rl-3-unterwelten',
    stills: ['rl-3-a', 'rl-3-b', 'rl-3-c'],
    lead: 'Whenever on board, I often wonder about all the old ruins, remains, and other relics that we are passing through, without any notice.',
    process:
      'This was a spontaneous capture due to how full these trains usually are. The patchy nature of the scan means many pieces are missing. Yet, this supports my illustration on the fragmented nature of our memories.',
  },
  {
    id: 'faeriern-brucke',
    num: 'iv',
    title: 'Færiern Brucke',
    season: 'Summer 2023',
    capture: 'Video capture',
    place: 'Admiralbrücke',
    placeLong: 'Admiralbrücke, Landwehrkanal',
    video: 'rl-4-faeriern-brucke',
    stills: ['rl-4-a', 'rl-4-b', 'rl-4-c'],
    lead: 'A popular bridge along the canal for the folk und færies zu feiern.',
    process:
      'The structure and layout of this place challenged me with bringing a whole new form and animation instead of relying upon the existing structure. It was the first place where I felt I was drawing the veil instead of simply stumbling across it.',
  },
  {
    id: 'follys-pond',
    num: 'v',
    title: 'Follys Pond',
    season: 'Autumn 2023',
    capture: 'LiDAR capture',
    place: 'Pond Park',
    placeLong: 'Pond Park',
    video: 'rl-5-follys-pond',
    stills: ['rl-5-a', 'rl-5-b', 'rl-5-c'],
    lead: 'A serene yet shady place. It feels as though it occupies many different kinds of memories. From the pensive and forlorn to the hidden and half-told.',
    process:
      'In particular these covered walkways have instilled a childlike feeling of finding that secret garden.',
  },
]

export default {
  name: 'RememberingLinnBody',
  components: { LoopVideo },
  data() {
    return { chapters: CHAPTERS, IMG: '/images/projects/remembering-linn' }
  },
}
</script>

<style lang="scss" scoped>
$wide: 56rem;

.rl p {
  line-height: 1.55;
}
.rl__label {
  margin: 0 0 var(--space-xs);
  font-family: var(--font-primary);
  font-size: 0.75rem;
  font-weight: 400;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--color-contrast-medium);
}
.rl__lede {
  font-size: var(--text-lg);
  line-height: 1.35 !important;
  color: var(--color-contrast-higher);
  max-width: 34ch;
}
.rl__hint {
  font-family: var(--font-secondary);
  font-size: 0.8rem;
  color: var(--color-contrast-medium);
}

// --- opening ---
.rl__intro {
  display: grid;
  gap: var(--space-lg);
  @media (min-width: $wide) {
    grid-template-columns: minmax(0, 1.6fr) minmax(0, 1fr);
    gap: var(--space-xl);
    align-items: end;
  }
}
.rl__intro-text > * + * {
  margin-top: var(--space-sm);
}
.rl__intro-text > p:not(.rl__lede):not(.rl__hint) {
  max-width: 60ch;
}
.rl__index ol {
  list-style: none;
  margin: 0;
  padding: 0;
}
.rl__index-link {
  display: grid;
  grid-template-columns: 2.5rem 1fr auto;
  gap: var(--space-xs);
  padding: var(--space-xxs) 0;
  border-top: 1px solid var(--color-contrast-lower);
  color: var(--color-contrast-high);
  text-decoration: none;
  transition: color 0.2s;
  &:hover,
  &:focus-visible {
    color: var(--color-contrast-higher);
  }
}
.rl__index li:last-child .rl__index-link {
  border-bottom: 1px solid var(--color-contrast-lower);
}
.rl__num,
.rl-chapter__num {
  font-family: var(--font-secondary);
  color: var(--color-contrast-medium);
}
.rl__index-place {
  color: var(--color-contrast-medium);
  font-size: 0.85em;
}

// --- chapters ---
// Phone: title, video, still, text, more stills, stacked.
// Desktop: text column beside a tall video, sides alternating per chapter,
// then a row of stills across the full width.
.rl-chapter {
  display: grid;
  gap: var(--space-md);
  margin-top: var(--space-xxl);
  padding-top: var(--space-lg);
  border-top: 1px solid var(--color-contrast-lower);
  scroll-margin-top: calc(var(--header-height, 70px) + var(--space-sm));

  @media (min-width: $wide) {
    grid-template-columns: minmax(0, 1fr) auto;
    grid-template-rows: auto auto 1fr auto;
    grid-template-areas:
      'head video'
      'still video'
      'text video'
      'stills stills';
    column-gap: var(--space-xl);
    row-gap: var(--space-md);

    &--flip {
      grid-template-columns: auto minmax(0, 1fr);
      grid-template-areas:
        'video head'
        'video still'
        'video text'
        'stills stills';
    }
    .rl-chapter__head {
      grid-area: head;
    }
    .rl-chapter__video {
      grid-area: video;
    }
    .rl-chapter__still {
      grid-area: still;
    }
    .rl-chapter__text {
      grid-area: text;
    }
    .rl-chapter__stills {
      grid-area: stills;
    }
  }
}
.rl-chapter__video {
  width: 100%;
  max-width: 26rem;
  justify-self: center;
  @media (min-width: $wide) {
    // a tall phone-shaped frame, as the series was made
    width: calc(min(80vh, 46rem) * 9 / 16);
    max-width: none;
  }
}
.rl-chapter__still {
  margin: 0;
}
.rl-chapter__text {
  max-width: 60ch;
  margin: 0;
  color: var(--color-contrast-medium);
}
.rl-chapter__stills {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: var(--space-sm);
  figure {
    margin: 0;
  }
  figure:first-child {
    grid-column: 1 / -1;
  }
  @media (min-width: $wide) {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    figure:first-child {
      grid-column: auto;
    }
  }
}
// The real photo: a fixed 16:9 frame (the U8 one is portrait), full in the lightbox.
// Grayscale until hovered or focused, then the colour fades in.
.rl-chapter__place {
  img {
    aspect-ratio: 16 / 9;
    object-fit: cover;
    filter: grayscale(1);
    transition: filter 0.9s ease;
  }
  &:hover img,
  &:focus-within img {
    filter: grayscale(0);
  }
  figcaption {
    margin-top: var(--space-xxs);
    font-family: var(--font-secondary);
    font-size: 0.75rem;
    color: var(--color-contrast-medium);
  }
}
.rl-chapter figure img {
  display: block;
  width: 100%;
  height: auto;
}
.rl-chapter__num {
  margin: 0;
  font-size: 0.85rem;
}
.rl-chapter__title {
  margin: var(--space-xxs) 0 0;
  font-size: var(--text-xxxl);
  line-height: 1;
  letter-spacing: -0.02em;
}
.rl-chapter__meta {
  margin: var(--space-xs) 0 0;
  font-family: var(--font-secondary);
  font-size: 0.8rem;
  color: var(--color-contrast-medium);
}
.rl-chapter__lead {
  margin: var(--space-sm) 0 0;
  max-width: 44ch;
  font-size: var(--text-md);
  color: var(--color-contrast-higher);
}

// --- closing ---
.rl__outro {
  margin-top: var(--space-xxl);
  padding-top: var(--space-lg);
  border-top: 1px solid var(--color-contrast-lower);
}
.rl__reflection {
  max-width: 44ch;
  font-size: var(--text-md);
}
.rl__cols {
  display: grid;
  gap: var(--space-lg);
  margin-top: var(--space-xl);
  @media (min-width: $wide) {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
  p {
    margin: 0;
    font-size: 1.05rem;
  }
  p + p {
    margin-top: var(--space-sm);
  }
}
</style>
