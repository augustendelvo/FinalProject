<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { requiredValidator, emailValidator, simplePasswordValidator } from '@/utils/validators'

const theme = ref('light')
const isPasswordVisible = ref(false)
const router = useRouter()

const formDataDefault = {
  email: '',
  password: '',
}

const formData = ref({ ...formDataDefault })
const refVForm = ref()

// Frontend-only form action state
const formAction = ref({
  formProcess: false,
  formStatus: 200,
  formErrorMessage: '',
  formSuccessMessage: '',
})

function toggleTheme() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
}

// Mock login logic (frontend-only)
const onLogin = () => {
  formAction.value.formProcess = true

  setTimeout(() => {
    formAction.value.formSuccessMessage = 'Successfully logged in (mock)'
    formAction.value.formProcess = false
    router.replace('/Homepage')
  }, 800)
}

const onFormSubmit = () => {
  refVForm.value?.validate().then(({ valid }) => {
    if (valid) onLogin()
  })
}
</script>

<template>
  <div class="theme-wrapper" :class="theme">
    <v-responsive class="d-flex align-center justify-center" style="min-height: 100vh">
      <v-app :theme="theme">
        <v-app-bar color="transparent" flat>
          <v-spacer />
          <v-btn
            :prepend-icon="theme === 'light' ? 'mdi-weather-sunny' : 'mdi-weather-night'"
            class="mx-2"
            variant="text"
            @click="toggleTheme"
          />
        </v-app-bar>

        <v-main>
          <v-container class="fill-height d-flex align-center justify-center">
            <v-card
              class="pa-6"
              elevation="10"
              rounded="xl"
              style="width: 360px"
              :style="
                theme === 'dark'
                  ? 'background-color: #1e293b; color: white;'
                  : 'background-color: #e3f2fd; color: #0d47a1;'
              "
            >
              <h2
                class="text-center mb-6 py-5"
                style="font-family: 'Comic Sans MS', cursive; font-weight: bold"
              >
                Hydroswift
              </h2>

              <v-form ref="refVForm" @submit.prevent="onFormSubmit">
                <v-text-field
                  v-model="formData.email"
                  label="Username"
                  :rules="[requiredValidator, emailValidator]"
                  variant="outlined"
                  class="mb-4"
                  density="comfortable"
                  rounded
                />

                <v-text-field
                  v-model="formData.password"
                  :type="isPasswordVisible ? 'text' : 'password'"
                  label="Password"
                  :rules="[requiredValidator, simplePasswordValidator]"
                  prepend-inner-icon="mdi-lock"
                  :append-inner-icon="isPasswordVisible ? 'mdi-eye-off' : 'mdi-eye'"
                  @click:append-inner="isPasswordVisible = !isPasswordVisible"
                  variant="outlined"
                  class="mb-2"
                  density="comfortable"
                  rounded
                />

                <v-btn
                  type="submit"
                  block
                  size="large"
                  variant="flat"
                  class="mb-4"
                  style="font-weight: bold; font-style: italic"
                  prepend-icon="mdi-login"
                >
                  Log in
                </v-btn>
              </v-form>

              <div class="d-flex align-center justify-space-between text-caption mb-4">
                <v-checkbox label="Remember" hide-details density="compact" />
                <a href="#" class="text-decoration-none"><u>Forgot password</u></a>
              </div>

              <div class="d-flex align-center justify-center mb-3 text-grey">
                <span>──────── or ────────</span>
              </div>

              <div class="text-center text-body-2">
                No account yet?
                <u><router-link to="/Usertype">Register</router-link></u>
              </div>
            </v-card>
          </v-container>
        </v-main>

        <v-footer
          app
          class="justify-center"
          :style="
            theme === 'dark'
              ? 'background-color: #0d1117; color: white;'
              : 'background-color: #bbdefb; color: #0d47a1;'
          "
        >
          <span>
            Caraga State University
            <h4 class="py-1 text-center"><u>HYDROSWIFT</u></h4>
          </span>
        </v-footer>
      </v-app>
    </v-responsive>
  </div>
</template>

<style scoped>
.theme-wrapper {
  position: relative;
  min-height: 100vh;
  overflow: hidden;
}

.theme-wrapper::before {
  content: '';
  position: fixed;
  inset: 0;
  background: url('/image/hs-bg.jpg') center/cover no-repeat;
  z-index: 0;
}

.theme-wrapper.dark::before {
  filter: brightness(0.6);
}

.v-main,
.v-application {
  background-color: transparent !important;
}

a:hover {
  text-decoration: underline;
}
</style>
