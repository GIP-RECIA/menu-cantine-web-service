<!--
 Copyright (C) 2023 GIP-RECIA, Inc.

 Licensed under the Apache License, Version 2.0 (the "License");
 you may not use this file except in compliance with the License.
 You may obtain a copy of the License at

     http://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
-->

<script setup lang="ts">
import {
  faArrowLeft,
} from '@fortawesome/free-solid-svg-icons'

import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { onMounted, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import MenuChoixPlat from '@/components/MenuChoixPlat.vue'
import PageLayout from '@/components/PageLayout.vue'
import { getMenu } from '@/services/api'

const { t } = useI18n()
const weekMenu = ref()

function displayModal(choix: unknown) {
  console.warn('Clic sur', choix)
}

function urlImage(img: string) {
  return `${import.meta.env.VITE_BASE_URI}/img/${img}`
}

onMounted(async () => {
  weekMenu.value = await getMenu('TEST')
  console.warn('Menu reçu', weekMenu.value)
})
</script>

<template>
  <div class="container">
    <PageLayout
      :title="t('page.index.h1')"
    >
      <template #back>
        <a
          href="/portail"
          target="_self"
          class="btn-tertiary circle"
          title="Retour à l'accueil"
        >
          <FontAwesomeIcon
            :icon="faArrowLeft"
          />
        </a>
      </template>
      <template v-if="weekMenu">
        <article
          v-for="(day, idxDay) in weekMenu.jours"
          :key="idxDay"
        >
          <h2>{{ day.jour }}</h2>
          <section
            v-for="(repas, idxRepas) in day.destinations"
            :key="idxRepas"
          >
            <h3>{{ repas.name }}</h3>
            <template
              v-for="(partie, idx) in repas.menu"
              :key="idx"
            >
              <MenuChoixPlat
                v-if="!partie.typeVide"
                :partie="partie"
                :display-modal="displayModal"
                :url-img="urlImage"
                :gem-rcn-data="[]"
                :nb-plats="partie.nbPlats"
              />
            </template>
          </section>
        </article>
      </template>
    </PageLayout>
  </div>
</template>

<style scoped lang="scss">
@use 'sass:map';
@use '@/assets/scoped' as *;

.page-layout {
  > header > .heading > .btn-tertiary {
    align-self: flex-start;
    font-size: var(--#{$prefix}font-size-md);
  }
}
</style>
