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
  faChevronLeft,
  faChevronRight,
} from '@fortawesome/free-solid-svg-icons'

import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { Navigation } from 'swiper/modules'
import { Swiper, SwiperSlide } from 'swiper/vue'
import { onMounted, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import ErrorState from '@/components/ErrorState.vue'
import MenuJour from '@/components/MenuJour.vue'
import MenuModal from '@/components/MenuModal.vue'
import PageLayout from '@/components/PageLayout.vue'
import { getMenu } from '@/services/api'
import { errorHandler } from '@/utils/axiosUtils.ts'
import 'swiper/css'
import 'swiper/css/navigation'

const { t } = useI18n()
type LoadStatus = 'loading' | 'success' | 'error'
const status = ref<LoadStatus>('loading')
const weekMenu = ref()
const selectedDish = ref()

function displayModal(dish: unknown) {
  selectedDish.value = dish
}

function urlImage(img: string) {
  return `${import.meta.env.VITE_BASE_URI}/img/${img}`
}

function removeYearFromDate(date: string) {
  if (!date)
    return ''
  const dateParts = date.split(' ')
  return `${dateParts[0]} ${dateParts[1]}`
}

async function loadWeek(date?: string) {
  status.value = 'loading'
  try {
    weekMenu.value = await getMenu('0281197Z', date)
    status.value = 'success'
  }
  catch (e) {
    errorHandler(e)
    status.value = 'error'
  }
}

onMounted(async () => {
  loadWeek()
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
      <header
        v-if="weekMenu"
        class="week-nav"
      >
        <button
          v-if="weekMenu.previousWeek"
          type="button"
          class="btn-secondary small circle"
          title="Semaine précédente"
          @click="loadWeek(weekMenu.previousWeek)"
        >
          <FontAwesomeIcon :icon="faChevronLeft" />
        </button>
        <span>{{ removeYearFromDate(weekMenu.debut) }}</span>
        <span> au {{ removeYearFromDate(weekMenu.fin) }}</span>
        <button
          v-if="weekMenu.nextWeek"
          type="button"
          class="btn-secondary small circle"
          title="Semaine suivante"
          @click="loadWeek(weekMenu.nextWeek)"
        >
          <FontAwesomeIcon :icon="faChevronRight" />
        </button>
      </header>
      <p v-if="status === 'loading'">
        Chargement…
      </p>
      <ErrorState v-else-if="status === 'error'" />
      <p v-else-if="weekMenu.nbJours === 0">
        Aucun menu n'a été trouvé pour cette semaine.
      </p>
      <Swiper
        v-else
        :modules="[Navigation]"
        navigation
        :slides-per-view="1"
        :breakpoints="{
          576: { slidesPerView: 2 },
          768: { slidesPerView: 3 },
          992: { slidesPerView: 5 },
        }"
      >
        <SwiperSlide
          v-for="(day, idxDay) in weekMenu.jours"
          :key="idxDay"
        >
          <MenuJour
            :day="day"
            :display-modal="displayModal"
            :url-img="urlImage"
            :gem-rcn-data="[]"
          />
        </SwiperSlide>
      </Swiper>

      <MenuModal
        v-if="selectedDish"
        :dish="selectedDish"
        :gem-rcn-data="[]"
        :url-img="urlImage"
        @close="selectedDish = undefined"
      />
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

.week-nav {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
  background-color: #545454;
  color: white;
  font-size: 16px;

  > button {
    color: #d0d0d0;
    background-color: transparent;
    border: 0;
    font-size: 32px;
    font-weight: bold;
    padding: 0 16px;
    cursor: pointer;
  }

  > span {
    white-space: nowrap;
  }
}

.swiper {
  width: 100%;
}
</style>
