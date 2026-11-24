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
import { onMounted } from 'vue'
import { useI18n } from 'vue-i18n'
import MenuChoixPlat from '@/components/MenuChoixPlat.vue'
import PageLayout from '@/components/PageLayout.vue'
import { getMenu } from '@/services/api'

const { t } = useI18n()
const fauxPlat = {
  choix: [
    { family: 'Entrée', name: 'Raclette', allergens: 'Monoxyde de dihydrogène' },
    { family: 'Plat', name: 'Burger végé', allergens: 'Céléri' },
  ],
}

function displayModal(choix: unknown) {
  console.warn('Clic sur', choix)
}

function urlImage(img: string) {
  return img
}

onMounted(async () => {
  const menu = await getMenu('TEST')
  console.warn('Menu reçu', menu)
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
    </PageLayout>
    <MenuChoixPlat
      :partie="fauxPlat"
      :display-modal="displayModal"
      :url-img="urlImage"
      :gem-rcn-data="[]"
      :nb-plats="2"
    />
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
