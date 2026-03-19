<template>
  <v-app-bar flat app color="transparent" class="header-appbar">
    <v-container>
      <v-row align="center" justify="space-between" no-gutters>
        <v-col cols="auto" class="d-flex align-center">
          <v-app-bar-nav-icon class="d-md-none" @click="drawer = !drawer" />
          <v-img src="/images/logo.png" alt="logo" contain max-width="140" loading="lazy" />
        </v-col>

        <v-col cols="auto" class="d-none d-md-flex">
          <v-row class="mx-0" align="center" no-gutters>
            <v-btn text class="nav-link" @click="scrollTo('services')">Services</v-btn>
            <v-btn text class="nav-link" @click="scrollTo('about')">About</v-btn>
            <v-btn text class="nav-link" @click="scrollTo('resources')">Resources</v-btn>
            <v-btn text class="nav-link" @click="scrollTo('contact')">Contact</v-btn>
           <v-btn color="primary" class="ml-4" elevation="2" @click="scrollTo('resources')">Get Started</v-btn>
       </v-row> 
        </v-col>

      </v-row>
    </v-container>
        <v-navigation-drawer v-model="drawer" temporary class="mobile-drawer d-md-none" width="280" elevation="4">
          <v-list nav>
            <v-list-item @click="onNav('services')" :class="{active: activeSection==='services'}" role="button" tabindex="0">
              <v-list-item-title>Services</v-list-item-title>
            </v-list-item>
            <v-list-item @click="onNav('about')" :class="{active: activeSection==='about'}" role="button" tabindex="0">
              <v-list-item-title>About</v-list-item-title>
            </v-list-item>
            <v-list-item @click="onNav('resources')" :class="{active: activeSection==='resources'}" role="button" tabindex="0">
              <v-list-item-title>Resources</v-list-item-title>
            </v-list-item>
            <v-list-item @click="onNav('contact')" :class="{active: activeSection==='contact'}" role="button" tabindex="0">
              <v-list-item-title>Contact</v-list-item-title>
            </v-list-item>
          </v-list>
        </v-navigation-drawer>
  </v-app-bar>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const drawer = ref(false)
const activeSection = ref('')

function scrollTo(id){
  const el = document.getElementById(id)
  if(!el) return
  const header = document.querySelector('.header-appbar')
  const headerHeight = header ? header.offsetHeight : 0
  const y = el.getBoundingClientRect().top + window.pageYOffset - headerHeight - 16
  window.scrollTo({ top: y, behavior: 'smooth' })
}

function onNav(id){
  drawer.value = false
  // small timeout to allow drawer to close smoothly
  setTimeout(()=> scrollTo(id), 150)
}

let observer = null
const sectionIds = ['hero','services','about','resources','contact']

function handleIntersections(entries){
  entries.forEach(entry => {
    if(entry.isIntersecting){
      activeSection.value = entry.target.id || ''
    }
  })
}

onMounted(()=>{
  // create an intersection observer to mark active section
  observer = new IntersectionObserver(handleIntersections, {
    root: null,
    rootMargin: '-40% 0px -55% 0px',
    threshold: 0.01
  })

  sectionIds.forEach(id => {
    const el = document.getElementById(id)
    if(el) observer.observe(el)
  })

  // close drawer on escape
  window.addEventListener('keydown', onKeydown)
})

onBeforeUnmount(()=>{
  if(observer){
    observer.disconnect()
    observer = null
  }
  window.removeEventListener('keydown', onKeydown)
})

function onKeydown(e){
  if(e.key === 'Escape' && drawer.value){
    drawer.value = false
  }
}
</script>

<style scoped>
.header-appbar{padding-top:12px;padding-bottom:12px}
.nav-link{font-weight:600;color:var(--v-theme-on-surface);text-transform:none}
.nav-link.active{color:var(--v-theme-primary)}
.v-navigation-drawer .v-list-item{cursor:pointer}
.mobile-drawer{background:var(--v-theme-surface);z-index:2200}
.v-app-bar-nav-icon{color:var(--v-theme-on-surface)}
.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}
</style>
