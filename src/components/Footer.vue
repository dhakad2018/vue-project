<template>
  <v-footer id="contact" padless class="footer">
    <v-container>
      <v-row class="footer-row">
        <v-col cols="12" md="4">
          <v-img src="/images/logo-footer.png" alt="logo" contain max-width="160" loading="lazy" />
          <div class="mt-4">© {{ new Date().getFullYear() }} Intricare. All rights reserved.</div>
        </v-col>

        <v-col cols="12" md="4">
          <div class="footer-section">
            <div class="footer-title">Products</div>
            <v-list dense>
              <v-list-item class="px-0">Care Platform</v-list-item>
              <v-list-item class="px-0">Analytics</v-list-item>
              <v-list-item class="px-0">Integrations</v-list-item>
            </v-list>
          </div>
        </v-col>

        <v-col cols="12" md="4">
          <div class="footer-section">
            <div class="footer-title">Contact</div>
            <div>support@intricare.example</div>
            <div class="mt-2">+1 (555) 123-4567</div>
          </div>
        </v-col>
      </v-row>
    </v-container>
  </v-footer>
</template>

<script setup>
</script>

<style scoped>
.footer{background:var(--v-theme-surface);padding:56px 0}
.footer-row{max-width:1200px;margin:0 auto}
.footer-title{font-weight:700;margin-bottom:8px}
.footer-section{color:var(--v-theme-on-surface)}
.footer div{font-size:14px}
</style>
