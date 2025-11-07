<template>
  <div id="app">
    <AppBar
      :page-types="pageTypes"
      :current-device="currentDevice"
      :active-page-type="activePageType"
      @update:currentDevice="currentDevice = $event"
      @update:activePageType="activePageType = $event"
    />

    <div class="preview-container" :class="{ 'lines-bg': canPreview }">
      <div
        v-if="canPreview"
        class="preview-panel transition-all duration-500"
        :class="previewConfig[currentDevice].class"
      >
        <div  class="preview-frame shadow-2xl">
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
              :key="activePageType"
              :title="currentPageData.title"
              :blocks="currentPageData.blocks"
              :actions="currentPageData.actions"
              :is-mobile="currentDevice === 'mobile'"
            />
          </transition>
        </div>
      </div>

      <div v-else class="flex flex-col items-center justify-center text-white text-center">
        <h2 class="text-2xl font-bold">Device too small</h2>

        <p class="small-device-text text-sm mt-2">
          Your screen is too small to preview this page.
          Please use a larger screen to preview this page.
        </p>

        <button class="bg-primary transition duration-300 hover:opacity-90 px-4 py-2 rounded-md mt-3" @click="currentDevice = 'mobile'">
          Preview on Mobile
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import SvgIcon from '@jamescoyle/vue-icon';
import AppBar from './components/AppBar.vue';
import GenericTemplate from './components/GenericTemplate.vue'
import { mdiCellphone, mdiLaptop } from '@mdi/js';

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
      screenWidth: typeof window !== 'undefined' ? window.innerWidth : 0,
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
            },
            {
              type: 'video', embedUrl: 'https://www.youtube.com/embed/v7AYKMP6rOE'
            },
            {
              type: 'text',
              content: '<h3>About the Program</h3><p>Our program is built on proven principles of progressive overload and sustainable habit formation. Whether you\'re just starting out or looking to level up, we meet you where you are.</p>'
            },
            {
              type: 'text',
              content: '<h3>Ready to start?</h3><p>Try it free for 14 days. Cancel anytime, no questions asked.</p>'
            },
            {
              type: 'text',
              content: '<h3>Success Stories</h3><p>"I lost 15 pounds in just 4 weeks and gained so much energy. The structured approach made all the difference." - Sarah M.</p><p>"Best investment I\'ve made in my health. The community support kept me motivated every single day." - Michael T.</p>'
            },
            {
              type: 'text',
              content: '<h3>Program Structure</h3><p>Week 1 focuses on building foundational strength and establishing healthy habits. Week 2 introduces progressive challenges. Week 3 ramps up intensity with advanced techniques. Week 4 brings it all together with a comprehensive assessment and next steps.</p>'
            },
            {
              type: 'text',
              content: '<h3>Frequently Asked Questions</h3><p><strong>Do I need equipment?</strong> No, all workouts can be done with bodyweight or minimal equipment.</p><p><strong>Can I do this at home?</strong> Yes, all workouts are designed to be done anywhere.</p><p><strong>What if I\'m a beginner?</strong> The program includes modifications for all fitness levels.</p>'
            },
            {
              type: 'text',
              content: '<h3>Community Benefits</h3><p>Join thousands of members in our private community. Get daily motivation, share your progress, ask questions, and celebrate wins together. Our community is supportive, encouraging, and always ready to help you succeed.</p>'
            },
            {
              type: 'text',
              content: '<h3>Nutrition Support</h3><p>Receive personalized meal plans, grocery lists, and recipe guides. Learn about portion control, meal timing, and how to fuel your body for optimal results. Our nutrition guidance is practical, sustainable, and designed to fit your lifestyle.</p>'
            },
            {
              type: 'text',
              content: '<h3>Progress Tracking</h3><p>Track your workouts, measurements, and milestones all in one place. See your progress over time with detailed analytics and visual charts. Set goals, celebrate achievements, and stay accountable to your fitness journey.</p>'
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
            },
            {
              type: 'text',
              content: '<h3>Meet Your Instructor</h3><p>Join certified yoga instructor Jessica Chen, with over 10 years of experience teaching vinyasa flow. Jessica specializes in making yoga accessible to all levels, combining strength, flexibility, and mindfulness in every session.</p>'
            },
            {
              type: 'text',
              content: '<h3>What to Expect</h3><p>This 60-minute flow will begin with gentle warm-up stretches, move into dynamic standing poses, include a series of sun salutations, and conclude with restorative poses and a guided meditation. Perfect for beginners and experienced practitioners alike.</p>'
            },
            {
              type: 'text',
              content: '<h3>Location & Details</h3><p>The session will be held at our main studio located at 123 Wellness Street. Free parking is available. Please arrive 10 minutes early to set up your mat. The studio provides all necessary props, though you\'re welcome to bring your own.</p>'
            },
            {
              type: 'text',
              content: '<h3>Past Participants Say</h3><p>"The most peaceful hour of my week. Jessica creates such a welcoming atmosphere." - Emma L.</p><p>"I was nervous as a beginner, but Jessica made me feel completely comfortable. Can\'t wait for the next session!" - David K.</p>'
            },
            {
              type: 'text',
              content: '<h3>Benefits of This Session</h3><p>This yoga flow will help improve flexibility, reduce stress, increase body awareness, enhance balance and coordination, and provide a sense of calm and mental clarity. Regular practice can lead to better sleep, reduced anxiety, and improved overall well-being.</p>'
            },
            {
              type: 'text',
              content: '<h3>Schedule & Registration</h3><p>Saturday, November 9th at 10:00 AM PST. Registration is free but required. Spaces are limited to ensure personalized attention. Register now to secure your spot. You\'ll receive a confirmation email with all the details.</p>'
            }
          ]
        },
        sales: {
          title: "Premium Membership",
          actions: [
            {
              button_text: "Start Free Trial",
              pricing_text: "From $29/month",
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
            },
            {
              type: 'text',
              content: '<h3>Member Testimonials</h3><p>"Premium membership transformed my fitness journey. Having access to everything in one place is incredible." - Jennifer R.</p><p>"The 1-on-1 coaching sessions alone are worth the price. Best decision I\'ve made." - Robert P.</p>'
            },
            {
              type: 'text',
              content: '<h3>What\'s Included</h3><p>Your premium membership includes unlimited access to all programs, unlimited live classes, two 1-on-1 coaching sessions per month, custom meal plans tailored to your goals, priority customer support, exclusive member-only content, and early access to new programs and features.</p>'
            },
            {
              type: 'text',
              content: '<h3>Free vs Premium</h3><p>Free members get access to basic programs and limited content. Premium members get everything: all programs, unlimited classes, personal coaching, custom meal plans, and priority support. Upgrade today and unlock your full potential.</p>'
            },
            {
              type: 'text',
              content: '<h3>Money-Back Guarantee</h3><p>Not satisfied? We offer a 30-day money-back guarantee. If you\'re not completely happy with your premium membership, contact us within 30 days for a full refund. No questions asked.</p>'
            },
            {
              type: 'text',
              content: '<h3>Frequently Asked Questions</h3><p><strong>Can I cancel anytime?</strong> Yes, cancel your subscription at any time with no penalties.</p><p><strong>What if I have questions?</strong> Premium members get priority support with response times under 2 hours.</p><p><strong>Are coaching sessions included?</strong> Yes, you get 2 sessions per month included in your membership.</p>'
            },
            {
              type: 'text',
              content: '<h3>Success Stories</h3><p>Premium members see 3x faster results on average. With personalized coaching, custom meal plans, and unlimited access to all resources, you have everything you need to succeed. Join thousands of members who have transformed their lives with premium membership.</p>'
            },
            {
              type: 'text',
              content: '<h3>Special Offer</h3><p>Start your free 14-day trial today. No credit card required to start. After your trial, continue for just $29/month. Cancel anytime during your trial with no charges. This offer is available for a limited time only.</p>'
            }
          ]
        }
      }
    }
  },
  mounted() {
    this.setBreakpoints();
    this.updateScreenWidth();
    window.addEventListener('resize', this.updateScreenWidth);
  },
  beforeDestroy() {
    window.removeEventListener('resize', this.updateScreenWidth);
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
        laptop: {
          icon: mdiLaptop,
          name: 'Laptop',
          class: 'laptop-panel',
          breakpoint: this.breakpoints.laptop,
        }
      }
    },
    canPreview() {
      if (this.currentDevice === 'mobile') {
        return true
      }
      
      const previewBreakpoint = this.breakpoints[this.currentDevice];

      if (!previewBreakpoint) {
        return false;
      }

      return this.screenWidth > previewBreakpoint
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

      const makeInt = (value) => {
        return parseInt(value.replace('px', ''));
      }

      this.breakpoints = {
        mobile: makeInt(getVar('--breakpoint-mobile')),
        laptop: makeInt(getVar('--breakpoint-laptop')),
      }
    },
    updateScreenWidth() {
      this.screenWidth = window.innerWidth;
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

.preview-container {
  flex: 1;
  display: flex;
  overflow: hidden;
  justify-content: center;
  background-color: #474747;

}
.lines-bg {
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

.laptop-panel {
  width: var(--breakpoint-laptop);
  min-width: var(--breakpoint-laptop);
  max-height: 800px;
}

.small-device-text {
  max-width: 350px
}
</style>
