<template>
  <v-container id="services" class="services-container" fluid>
    <v-row class="services-row" justify="center">
      <v-col cols="12" class="text-center mb-8">
        <div class="section-kicker">Our Services</div>
        <h2 class="section-title">End-to-end solutions for modern care</h2>
      </v-col>

      <v-col cols="12" md="6" lg="3" v-for="(s, i) in services" :key="i">
        <v-card elevation="2" class="service-card pa-6">
          <v-row no-gutters align="center">
            <v-col cols="auto" class="pr-4">
              <v-avatar size="56" class="service-icon">
                <v-img :src="s.icon" alt="icon" loading="lazy" />
              </v-avatar>
            </v-col>
            <v-col>
              <div class="service-title">{{ s.title }}</div>
              <div class="service-desc">{{ s.desc }}</div>
            </v-col>
          </v-row>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
const services = [
  { icon: '/images/icon-care.png', title: 'Care Management', desc: 'Coordinate care across teams and settings.' },
  { icon: '/images/icon-analytics.png', title: 'Analytics', desc: 'Actionable insights to improve outcomes.' },
  { icon: '/images/icon-integration.png', title: 'Integrations', desc: 'Connect EHRs and 3rd party tools.' },
  { icon: '/images/icon-security.png', title: 'Security & Compliance', desc: 'HIPAA-ready security controls.' }
]
</script>

<style scoped>
.services-container{padding:72px 20px}
.services-row{max-width:1200px;margin:0 auto}
.section-kicker{color:var(--v-theme-primary);font-weight:700;margin-bottom:8px}
.section-title{font-size:30px;margin:0 0 18px}
.service-card{height:100%;border-radius:12px}
.service-title{font-weight:700;margin-bottom:6px;font-size:16px}
.service-desc{color:rgba(0,0,0,0.72);font-size:14px}
.service-icon{background:rgba(0,0,0,0.04)}

@media(max-width:767px){
  .services-container{padding:48px 16px}
  .section-title{font-size:22px}
}
</style>
