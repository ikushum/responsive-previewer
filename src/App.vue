<template>
  <div id="app">
    <AppBar
      :page-types="pageTypes"
      :current-device="currentDevice"
      :active-page-type="activePageType"
      @update:currentDevice="currentDevice = $event"
      @update:activePageType="activePageType = $event"
    />

    <div class="preview-container">
      <div class="preview-panel transition-all duration-500" :class="previewConfig[currentDevice].class">
        <div class="preview-frame shadow-2xl">
          <transition
            mode="out-in"
            enter-active-class="transition-all duration-500 ease-out"
            leave-active-class="transition-all duration-250 ease-in"
            enter-class="opacity-0 translate-y-2"
            enter-to-class="opacity-100 translate-y-0"
            leave-class="opacity-100 translate-y-0"
            leave-to-class="opacity-0 -translate-y-2"
          >
            <GenericTemplate
              v-if="currentPageData"
              :key="activePageType"
              :title="currentPageData.title"
              :blocks="currentPageData.blocks"
              :actions="currentPageData.actions"
            />
          </transition>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import SvgIcon from '@jamescoyle/vue-icon';
import AppBar from './components/AppBar.vue';
import GenericTemplate from './components/GenericTemplate.vue'
import { mdiCellphone, mdiTablet, mdiLaptop } from '@mdi/js';

export default {
  name: 'App',
  components: {
    GenericTemplate,
    SvgIcon,
    AppBar
  },
  data() {
    return {
      currentDevice: 'mobile',
      breakpoints: {},
      activePageType: 'program',
      pageTypes: [
        { id: 'program', label: 'Program' },
        { id: 'event', label: 'Event' },
        { id: 'sales', label: 'Sales Page' }
      ],
      pageData: {
        program: {
          title: "Amari Fitness Program",
          actions: [
            {
              button_text: "Join Program",
              pricing_text: "From $197/month",
              post_join_text: "Joined"
            }
          ],
          blocks: [
            { type: 'hero', imageUrl: 'https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?w=800' },
            {
              type: 'text',
              content: '<h2>4 weeks. Every body. Every goal.</h2><p>Transform your fitness journey with our comprehensive program designed for all fitness levels. Get access to workouts, nutrition guides, and community support.</p>'
            },
            {
              type: 'text',
              content: '<h3>What You Get</h3><ul><li>4 weeks of structured workouts</li><li>Nutrition guidance</li><li>Community access</li><li>Progress tracking</li><li>Expert support</li></ul>'
            },
            {
              type: 'text',
              content: '<h3>About the Program</h3><p>Our program is built on proven principles of progressive overload and sustainable habit formation. Whether you\'re just starting out or looking to level up, we meet you where you are.</p>'
            }
          ]
        },
        event: {
          title: "Live Yoga Session",
          actions: [
            {
              button_text: "Register Now",
              pricing_text: "Free",
              post_join_text: "Registered"
            }
          ],
          blocks: [
            { type: 'hero', imageUrl: 'https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?w=800' },
            {
              type: 'text',
              content: '<h2>Join us for a live session</h2><p>Saturday, November 9th at 10:00 AM PST. A 60-minute flow suitable for all levels.</p>'
            },
            { type: 'video', embedUrl: 'https://www.youtube.com/embed/v7AYKMP6rOE' },
            {
              type: 'text',
              content: '<h3>What to Bring</h3><ul><li>Yoga mat</li><li>Water bottle</li><li>Comfortable clothes</li><li>Optional: blocks and strap</li></ul>'
            }
          ]
        },
        sales: {
          title: "Premium Membership",
          actions: [
            {
              button_text: "Start Free Trial",
              pricing_text: "Then $29/month",
              post_join_text: "Trial Started"
            }
          ],
          blocks: [
            { type: 'hero', imageUrl: 'https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=800' },
            {
              type: 'text',
              content: '<h2>Everything you need to succeed</h2><p>Get unlimited access to all programs, live classes, and premium content.</p>'
            },
            {
              type: 'text',
              content: '<h3>Premium Features</h3><ul><li>Access to all programs</li><li>Unlimited live classes</li><li>1-on-1 coaching sessions</li><li>Custom meal plans</li><li>Priority support</li></ul>'
            },
            {
              type: 'text',
              content: '<h3>Ready to start?</h3><p>Try it free for 14 days. Cancel anytime, no questions asked.</p>'
            }
          ]
        }
      }
    }
  },
  mounted() {
    this.setBreakpoints();
  },
  computed: {
    previewConfig () {
      return {
        mobile: {
          icon: mdiCellphone,
          name: 'Mobile',
          class: 'mobile-panel',
          breakpoint: this.breakpoints.mobile,
        },
        tablet: {
          icon: mdiTablet,
          name: 'Tablet',
          class: 'tablet-panel',
          breakpoint: this.breakpoints.tablet,
        },
        laptop: {
          icon: mdiLaptop,
          name: 'Laptop',
          class: 'laptop-panel',
          breakpoint: this.breakpoints.laptop,
        }
      }
    },
    currentPageData() {
      return this.pageData[this.activePageType]
    }
  },
  methods: {
    setBreakpoints() {
      const getVar = (varName) => {
        return getComputedStyle(document.documentElement).getPropertyValue(varName);
      }
      this.breakpoints = {
        mobile: getVar('--breakpoint-mobile'),
        tablet: getVar('--breakpoint-tablet'),
        laptop: getVar('--breakpoint-laptop'),
      }
    }
  }
}
</script>

<style scoped>
#app {
  display: flex;
  flex-direction: column;
  height: 100vh;
}

/* Preview Container */
.preview-container {
  flex: 1;
  display: flex;
  overflow: hidden;
  justify-content: center;
  background-color: #474747;
  /* Canvas grid */
  background-image:
    repeating-linear-gradient(
      to right,
      rgba(255, 255, 255, 0.04) 0,
      rgba(255, 255, 255, 0.04) 1px,
      transparent 1px,
      transparent 10px
    ),
    repeating-linear-gradient(
      to bottom,
      rgba(255, 255, 255, 0.04) 0,
      rgba(255, 255, 255, 0.04) 1px,
      transparent 1px,
      transparent 10px
    );
}

.preview-panel {
  display: flex;
  flex-direction: column;
  padding: 24px;
}

.preview-frame {
  border-radius: 20px;
  overflow: hidden;
}

.preview-label {
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  color: #6b7280;
  margin-bottom: 12px;
  letter-spacing: 0.05em;
}

.mobile-panel {
  max-height: 840px;
}

@media (min-width: 450px) {
  .mobile-panel {
    width: var(--breakpoint-mobile);
    min-width: var(--breakpoint-mobile);
    max-height: 840px;
  }
}

.tablet-panel {
  width: var(--breakpoint-tablet);
  min-width: var(--breakpoint-tablet);
  max-height: 1194px;
}

.laptop-panel {
  width: var(--breakpoint-laptop);
  min-width: var(--breakpoint-laptop);
  max-height: 800px;
}
</style>
