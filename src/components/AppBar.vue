<template>
  <div class="app-bar bg-stone-900 text-gray-300 text-md">
    <div class="relative inline-block text-left">
      <button
        ref="menuActivator"
        class="flex items-center transition duration-300 hover:text-white"
        @click="openMenu"
      >
        {{ pageTypes.find(pageType => pageType.id === activePageType).label }}

          <div class="transition duration-300" :class="isMenuOpen ? 'rotate-180' : 'rotate-0'">
            <SvgIcon
              type="mdi"
              size="20"
              :path="icons.mdiMenuDown"
            ></SvgIcon>
          </div>
        </button>

      <!-- Dropdown Menu -->
      <transition
        enter-active-class="transition-all ease-out duration-300"
        enter-class="opacity-0 transform -translate-y-2"
        enter-to-class="opacity-100 transform translate-y-0"
        leave-active-class="transition-all ease-in duration-200"
        leave-class="opacity-100 transform translate-y-0"
        leave-to-class="opacity-0 transform -translate-y-2"
      >
        <div
          v-if="isMenuOpen"
          class="bg-stone-900 text-gray-white absolute left-0 mt-2 w-40 rounded-lg overflow-hidden shadow-lg"
        >
          <a
            v-for="pageType in pageTypes"
            :key="pageType.id"
            :class="{'bg-zinc-700 text-white': activePageType === pageType.id}"
            class="cursor-pointer hover:text-white block px-4 py-2 text-md transition"
            @click="$emit('update:activePageType', pageType.id)"
          >
            {{ pageType.label }}
          </a>
        </div>
      </transition>

      <div id="dropdownMenu" class="hidden absolute right-0 mt-2 w-40 bg-white border border-gray-200 rounded-md shadow-lg">
        <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100">Profile</a>
        <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100">Settings</a>
        <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100">Logout</a>
      </div>
    </div>

    <div class="flex items-center ml-auto">
      <div 
        v-for="device in devices"
        :key="device.type"
        class="flex items-center relative group inline-block"
      >
        <button
          class="mx-1 text-gray-500 transition delay-150 duration-300 ease-in-out hover:scale-125"
          :class="{ 'text-white': currentDevice === device.type }"
          @click="$emit('update:currentDevice', device.type)"
        >
          <SvgIcon type="mdi" :path="device.icon" size="20"></SvgIcon>
        </button>

        <span
          class="absolute left-1 top-full mt-2 -translate-x-1/2 
            bg-gray-800 text-white text-sm px-2 py-1 rounded opacity-0 
            group-hover:opacity-100 whitespace-nowrap"
          >
          {{ device.name }}
        </span>
      </div>
    </div>
  </div>
</template>

<script>
import SvgIcon from '@jamescoyle/vue-icon';
import { mdiMenuDown, mdiCellphone, mdiTablet, mdiLaptop } from '@mdi/js';

export default {
  name: 'AppBar',
  components: {
    SvgIcon
  },
  props: {
    currentDevice: {
      type: String,
      required: true,
    },
    activePageType: {
      type: String,
      required: true,
    },
    pageTypes: {
      type: Array,
      default: () => [],
    },
  },
  data() {
    return {
      isMenuOpen: false,
      icons: {
        mdiMenuDown
      },
      devices: [
        {
          type: 'mobile',
          icon: mdiCellphone,
          name: 'Mobile',
        },
        {
          type: 'tablet',
          icon: mdiTablet,
          name: 'Tablet',
        },
        {
          type: 'laptop',
          icon: mdiLaptop,
          name: 'Laptop',
        }
      ]
    }
  },
  mounted() {
    document.addEventListener("click", this.handleClickOutside);
  },
  beforeDestroy() {
    document.removeEventListener("click", this.handleClickOutside);
  },
  methods: {
    openMenu() {
      this.isMenuOpen = !this.isMenuOpen;
    },
    handleClickOutside(e) {
      if (!this.$refs.menuActivator.contains(e.target)) {
        this.isMenuOpen = false;
     }
    }
  }
}
</script>

<style scoped>
.app-bar {
  display: flex;
  padding: 10px 15px;
  align-items: center;
}
</style>