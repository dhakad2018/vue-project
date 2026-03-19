<template>
  <v-container id="resources" class="cta-container" fluid>
    <v-row align="center" justify="center">
      <v-col cols="12" md="10">
        <v-sheet class="cta-sheet pa-10" elevation="4">
          <v-row align="center" no-gutters>
            <v-col cols="12" md="8">
              <h3 class="cta-title">Ready to transform care delivery?</h3>
              <p class="cta-desc">Schedule a personalized demo and see how Intricare adapts to your workflows.</p>
            </v-col>
            <v-col cols="12" md="4" class="d-flex justify-end">
              <v-btn color="primary" large>Request Demo</v-btn>
            </v-col>
          </v-row>
        </v-sheet>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
</script>

<style scoped>
.cta-container{padding:64px 20px}
.cta-sheet{background:linear-gradient(90deg, rgba(98,0,234,0.03), rgba(0,184,148,0.02));border-radius:12px}
.cta-row{max-width:1100px;margin:0 auto}
.cta-title{font-size:22px;margin:0 0 8px}
.cta-desc{color:rgba(0,0,0,0.7);margin-bottom:0}

@media(max-width:767px){
  .cta-container{padding:40px 16px}
  .cta-sheet{padding:22px}
  .cta-title{text-align:center}
  .cta-desc{text-align:center}
  .d-flex.justify-end{justify-content:center!important}
}
</style>
