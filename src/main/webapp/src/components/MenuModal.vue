<!--
 Copyright (C) 2024 GIP-RECIA https://www.recia.fr/
 @Author (C) 2024 GIP-RECIA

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
import type { PropType } from 'vue'

defineProps({
  dish: {
    type: Object,
    required: true,
  },
  gemRcnData: {
    type: Array as PropType<{ color: string, comment: string }[]>,
    required: true,
  },
  urlImg: {
    type: Function,
    required: true,
  },
})

defineEmits(['close'])
</script>

<template>
  <div
    class="modal-mask"
    @click="$emit('close')"
  >
    <div class="modal-wrapper">
      <div
        class="modal-container"
        @click.stop
      >
        <header>{{ dish.name }}</header>
        <div
          v-if="dish.labelsInfo"
          class="ifLabel"
        >
          <div
            v-for="(label, index) in dish.labelsInfo"
            :key="index"
            class="forLabel"
          >
            <img :src="urlImg(label.logo)">
            {{ label.nom }}
          </div>
        </div>
        <div
          v-if="dish.gemrcn"
          class="ifPlat"
        >
          <div
            v-for="(code_gemrcn, index) in dish.gemrcn"
            :key="index"
            class="forColor"
          >
            <span
              class="color"
              :style="`background-color:${gemRcnData[code_gemrcn].color};`"
            />
            <span>{{ gemRcnData[code_gemrcn].comment }}</span>
          </div>
        </div>
        <div
          v-if="dish.allergens && dish.allergens.length"
          class="ifAllergens"
        >
          <span
            class="color"
            style="background-color: #fb8f03"
          />
          <span v-if="dish.allergens.length > 1">Allergènes&#8239;:</span>
          <span v-if="dish.allergens.length === 1">Allergène&#8239;:</span>
          <ul>
            <li
              v-for="(elem, index) in dish.allergens"
              :key="index"
            >
              {{ elem }}
            </li>
          </ul>
        </div>
        <div
          v-if="dish.nutritions && dish.nutritions.length"
          class="ifNutrition"
        >
          <span
            class="color"
            style="background-color: #093ddf"
          />
          <span>Nutrition&#8239;:</span>
          <ul>
            <li
              v-for="(elem, index) in dish.nutritions"
              :key="index"
            >
              <span>{{ elem.name }}:</span>
              <span>{{ elem.value }}</span>
              <span>{{ elem.unit }}</span>
            </li>
          </ul>
        </div>
        <footer>
          <button
            class="modal-default-button"
            @click="$emit('close')"
          >
            Fermer
          </button>
        </footer>
      </div>
    </div>
  </div>
</template>

<style scoped lang='scss'>
.modal-mask {
  position: fixed;
  z-index: 9998;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: table;
  transition: opacity 0.3s ease;

  .modal-wrapper {
    display: table-cell;
    vertical-align: middle;

    .modal-container {
      header {
        //font-size: 110%;
        font-weight: bold;
        //padding-bottom: 0.5em;
      }

      footer {
        margin-top: 0.5em;
        text-align: right;
      }

      div {
        margin-top: 0.5em;
      }

      text-align: left;
      min-width: 300px;
      width: 50vw;
      margin: 0px auto;
      padding: 20px 30px;
      background-color: #f3f3f3;
      border-radius: 2px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.33);
      transition: all 0.3s ease;
      font-family: Helvetica, Arial, sans-serif;

      ul {
        margin: 0px;
      }

      img {
        height: 2em;
      }

      span.color {
        display: inline-block;
        width: 1em;
        height: 1em;
        border-radius: 0.5em;
        margin-right: 1px;
      }
    }
  }
}
</style>
