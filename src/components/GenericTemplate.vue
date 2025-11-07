<template>
  <div class="generic-template">
    <!-- Toolbar -->
    <div class="toolbar shadow-xl">
      <button v-if="isMobile" class="back-button">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="24"
          height="24"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
        >
          <path d="M19 12H5M12 19l-7-7 7-7" />
        </svg>
      </button>

      <h1 class="page-title">{{ title }}</h1>

      <button v-if="isMobile" class="bookmark-button" @click="toggleBookmark">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="24"
          height="24"
          viewBox="0 0 24 24"
          :fill="isBookmarked ? 'currentColor' : 'none'"
          stroke="currentColor"
          stroke-width="2"
        >
          <path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z" />
        </svg>
      </button>

      <template v-if="!isMobile">
        <div v-for="(action, index) in actions" :key="index" class="action-item">
          <button v-if="!isPurchased" class="bg-primary text-white text-xs px-4 py-2 rounded-lg mr-2" @click="scrollToCTA">
            {{ action.button_text }}
          </button>
        </div>
      </template>
    </div>

    <!-- Content/Blocks -->
    <div class="content-area" :class="{'mobile': isMobile}">
      <div v-if="!isMobile" class="flex items-center mb-1 container">
        <button class="back-button">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="20"
            height="20"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <path d="M19 12H5M12 19l-7-7 7-7" />
          </svg>
        </button>

        <div class="text-sm">Back</div>

        <button class="bookmark-button ml-auto mr-2" @click="toggleBookmark">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="20"
            height="20"
            viewBox="0 0 24 24"
            :fill="isBookmarked ? 'currentColor' : 'none'"
            stroke="currentColor"
            stroke-width="2"
          >
            <path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z" />
          </svg>
        </button>
      </div>

      <div v-for="(block, index) in heroBlock" :key="index" class="block" :class="{'container': !isMobile}">
        <!-- Hero Block -->
        <div class="hero-block">
          <img :src="block.imageUrl" :alt="'Hero image'" :class="{'mobile': isMobile}" />
        </div>
      </div>

      <div class="grid grid-cols-4" :class="{'container mt-5': !isMobile}">
        <div :class="isMobile ? 'col-span-4' : 'col-span-3 mr-10'">
          <div v-for="(block, index) in otherBlocks" :key="index" class="block" >
            <!-- Text Block -->
            <div
              v-if="block.type === 'text'"
              class="text-block"
              v-html="block.content"
            ></div>

            <!-- Video Block -->
            <div v-else-if="block.type === 'video'" class="video-block">
              <iframe
                :src="block.embedUrl"
                frameborder="0"
                :class="{'mobile': isMobile}"
                allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
                allowfullscreen
              ></iframe>
            </div>
          </div>
        </div>

        <div v-if="!isMobile" class="col-span-1">
          <div ref="stickyCtaContainer" class="sticky-cta-container pt-7 p-10 rounded-2xl">
            <transition
              mode="out-in"
              enter-active-class="transition-all duration-500 ease-out"
              leave-active-class="transition-all duration-250 ease-in"
              enter-class="opacity-0"
              enter-to-class="opacity-100"
              leave-class="opacity-100"
              leave-to-class="opacity-0"
            >
              <template v-if="!isPurchased">
                <div>
                  <h1 class="text-xl text-center font-bold mb-2">
                    {{ title }}
                  </h1>

                  <div v-for="(action, index) in actions" :key="index" class="mt-10">
                    <p
                      v-if="!isPurchased && action.pricing_text" 
                      class="text-primary text-center font-bold text-sm mb-2"
                    >
                      {{ action.pricing_text }}
                    </p>

                    <button
                      class="bg-primary text-white text-sm w-full py-3 rounded-lg hover:opacity-80"
                      @click="handleAction(action)"
                    >
                      {{ action.button_text }}
                    </button>
                  </div>
                </div>
              </template>

              <template v-else>
                <div v-for="(action, index) in actions" :key="index"  class="flex flex-col items-center w-full">
                  <div class="bg-primary mx-auto text-white font-bold text-sm px-3 py-2 rounded-full">
                    ✓ 
                  </div>

                  <div class="font-bold mb-6 my-1">
                    {{ action.post_join_text }}
                  </div>

                  <p
                    class="text-gray-500 text-center hover:opacity-80 text-xs mb-2"
                  >
                  You can undo this action.
                  </p>

                  <button
                    :class="isPurchased ? 'text-primary bg-blue-100 font-bold' : 'bg-primary  text-white'"
                    class="text-cen text-sm w-full py-3 rounded-xl"
                    @click="handleAction(action)"
                  >
                    ↺ Undo
                  </button>
                </div>
              </template>
            </transition>
          </div>
        </div>
      </div>
    </div>

    <div v-if="isMobile" class="actions-section">
      <transition
        mode="out-in"
        enter-active-class="transition-all duration-500 ease-out"
        leave-active-class="transition-all duration-250 ease-in"
        enter-class="opacity-0"
        enter-to-class="opacity-100"
        leave-class="opacity-100"
        leave-to-class="opacity-0"
      >
        <div v-if="!isPurchased" key="not purchased">
          <div v-for="(action, index) in actions" :key="index" class="action-item">
            <p
              v-if="action.pricing_text"
              class="text-primary font-bold mb-2"
            >
              {{ action.pricing_text }}
            </p>

            <button
              class="border-primary bg-primary text-white w-full py-3 font-bold rounded-lg hover:opacity-80"
              @click="handleAction(action)"
            >
              {{ action.button_text }}
            </button>
          </div>
        </div>

        <div v-else key="purchased">
          <div v-for="(action, index) in actions" :key="index" class="action-item">
            <p
              v-if="action.post_join_text"
              class="text-primary font-bold mb-2"
            >
              ✓ {{  action.post_join_text  }}
            </p>

            <button
              class="text-primary bg-blue-100 font-bold w-full py-3 font-bold rounded-lg hover:opacity-80"
              @click="handleAction(action)"
            >
              ↺ Undo
            </button>
          </div>
        </div>
      </transition>
    </div>
  </div>
</template>

<script>
export default {
  name: "GenericTemplate",
  props: {
    title: {
      type: String,
      required: true,
    },
    blocks: {
      type: Array,
      default: () => [],
    },
    actions: {
      type: Array,
      default: () => [],
    },
    isMobile: {
      type: Boolean,
      default: false,
    },
  },
  data() {
    return {
      isBookmarked: false,
      isPurchased: false,
    };
  },
  computed: {
    storageKey() {
      // Create a unique key based on the page title
      return `page_${this.title.replace(/\s+/g, "_").toLowerCase()}`;
    },
    heroBlock() {
      return this.blocks.filter(block => block.type === 'hero');
    },
    otherBlocks() {
      return this.blocks.filter(block => block.type !== 'hero');
    },
  },
  beforeMount() {
    this.loadState();
  },
  watch: {
    title() {
      // When switching pages, reload the state
      this.loadState();
    },
  },
  methods: {
    loadState() {
      const saved = localStorage.getItem(this.storageKey);
      if (saved) {
        const state = JSON.parse(saved);
        this.isBookmarked = state.isBookmarked || false;
        this.isPurchased = state.isPurchased || false;
      } else {
        this.isBookmarked = false;
        this.isPurchased = false;
      }
    },
    saveState() {
      localStorage.setItem(
        this.storageKey,
        JSON.stringify({
          isBookmarked: this.isBookmarked,
          isPurchased: this.isPurchased,
        })
      );
    },
    toggleBookmark() {
      this.isBookmarked = !this.isBookmarked;
      this.saveState();
    },
    handleAction() {
      this.isPurchased = !this.isPurchased;
      this.saveState();
    },
    scrollToCTA() {
      this.$refs.stickyCtaContainer.scrollIntoView({ behavior: 'smooth' });
    },
  },
};
</script>

<style scoped>
.generic-template {
  display: flex;
  flex-direction: column;
  height: 100%;
  background-color: var(--color-bg);
}

.container {
  margin-left: auto;
  margin-right: auto;
  max-width: 1000px;
}

/* Toolbar */
.toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 60px;
  padding: 0 16px;
  background-color: var(--color-bg);
  border-bottom: 1px solid var(--color-border);
}

.back-button,
.bookmark-button {
  background: none;
  border: none;
  cursor: pointer;
  padding: 8px;
  color: var(--color-text);
  transition: transform 0.2s ease;
}

.bookmark-button:active {
  transform: scale(0.9);
}

.page-title {
  font-size: 18px;
  font-weight: 600;
  color: var(--color-text);
}

/* Content Area */
.content-area {
  flex: 1;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
}

.content-area:not(.mobile) {
  padding: 24px;
}

.block {
  margin-bottom: 16px;
}

.hero-block img {
  width: 100%;
  height: auto;
  display: block;
}

.hero-block img:not(.mobile) {
  width: 100%;
  max-height: 500px;
  object-fit: cover;
  border-radius: 20px;
  object-position: top;
}

.text-block {
  padding: 0 16px;
  line-height: 1.6;
}

.text-block h2 {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 12px;
  color: var(--color-text);
}

.text-block h3 {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 10px;
  color: var(--color-text);
}

.text-block p {
  margin-bottom: 12px;
  color: #4b5563;
}

.text-block ul {
  margin-left: 20px;
  margin-bottom: 12px;
}

.text-block li {
  margin-bottom: 8px;
  color: #4b5563;
}

.video-block {
  padding: 0 16px;
}

.video-block iframe {
  width: 100%;
  height: 200px;
  border-radius: 8px;
}

.video-block iframe:not(.mobile) {
  height: 300px;
  border-radius: 20px;
}

/* Actions Section */
.actions-section {
  padding: 12px 16px;
  background-color: var(--color-bg);
  border-top: 1px solid var(--color-border);
  display: flex;
  flex-direction: column;
  justify-content: center;
  box-shadow: rgba(0, 0, 0, 0.15) 0px -15px 10px -10px;
}

.action-item {
  text-align: center;
}

.pricing-text {
  font-size: 14px;
  color: #6b7280;
  margin-bottom: 8px;
}

.sticky-cta-container {
  top: 0;
  /* display: flex;
  flex-direction: column;
  justify-content: center;
  min-height: 220px; */
  position: sticky;
  align-self: start;
  background-color: var(--color-bg);
  box-shadow: rgba(0, 0, 0, 0.24) 0px 3px 8px;
}

.sticky-cta-container h1 {
  line-height: 25px;
}
</style>
