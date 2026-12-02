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
  course: {
    type: Object as PropType<{ typeVide?: boolean, choix: Array<any> }>,
    required: true,
    validator: (val: { choix: unknown[] }) => Array.isArray(val.choix) && val.choix.length > 0,
  },
  displayModal: {
    type: Function,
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
  nbPlats: {
    type: Number,
    required: true,
  },
})
</script>

<template>
  <div id="menuchoixplat">
    <header :class="{ vide: course.typeVide }">
      <span>{{ course.choix[0].family }}</span>
    </header>
    <ul>
      <li
        v-for="(choix, idxChoix) in course.choix"
        :key="idxChoix"
        class="choix"
        :class="[{ vide: choix.typeVide, vide0: choix.typeVide && nbPlats <= idxChoix }]"
      >
        <div
          v-if="choix.nutritions
            || (choix.gemrcn && choix.gemrcn.length > 0)
            || (choix.allergens && choix.allergens.length > 0)
            || choix.labelsInfo"
          @click="displayModal(choix)"
        >
          <span
            v-if="choix.nutritions"
            class="nutrition colorText"
          >N</span>
          <span
            v-if="choix.allergens && (choix.allergens.length > 0)"
            class="allergen colorText"
          >A</span>
          <img
            v-if="choix.labelsInfo && choix.labelsInfo[0].logo "
            :src="urlImg(choix.labelsInfo[0].logo)"
          >
          <img
            v-if="choix.labelsInfo && choix.labelsInfo.length > 1 && choix.labelsInfo[1].logo "
            :src="urlImg(choix.labelsInfo[1].logo)"
          >
          <img
            v-if="choix.labelsInfo && choix.labelsInfo.length > 2 && choix.labelsInfo[2].logo "
            :src="urlImg(choix.labelsInfo[2].logo)"
          >
          <span>{{ choix.name }}</span>
          <span
            v-for="(code_gemrcn, idx) in choix.gemrcn"
            :key="idx"
            :style="`background-color:${gemRcnData[code_gemrcn].color};`"
            class="color"
          >&nbsp;
          </span>
        </div>
        <span v-else>{{ choix.name }}</span>
      </li>
    </ul>
  </div>
</template>

<style scoped lang='scss'>
div#menuchoixplat {
  header {
    padding-top: 4px;
    padding-bottom: 4px;

    &.vide {
      background-color: transparent;
    }

    span {
      margin-left: auto;
    }
  }

  .vide.vide0 {
    display: none;
  }

  span,
  .choix div {
    display: table;
    margin: auto;
    white-space: nowrap;
  }

  ul {
    padding-left: 0;
    padding-top: 0.5em;
    padding-bottom: 0.5em;

    li.choix {
      margin-top: 0.5em;
      margin-bottom: 0.5em;
      list-style-type: none;

      div {
        white-space: nowrap;

        img {
          cursor: pointer;
          height: 20px;
          margin-top: -3px;
          margin-bottom: -3px;
          margin-right: 2px;
        }

        > span {
          cursor: pointer;
          display: inline-block;

          &.color {
            width: 1em;
            height: 1em;
            border-radius: 0.5em;
            margin-right: 0.2ex;
            margin-left: 0.2ex;
          }

          &.colorText {
            line-height: 14px;
            border-radius: 1em;
            padding-left: 0.4em;
            padding-right: 0.4em;
            color: white;
            vertical-align: top;
            margin-right: 0.4ex;
            font-size: 10px;
            font-weight: bold;
          }

          &.allergen {
            background-color: #fb8f03;
          }

          &.nutrition {
            background-color: #093ddf;
          }
        }
      }
    }
  }
}

header {
  background-color: #d0d0d0;
  color: #303030;
  font-weight: bold;
}

.lundi header deleted {
  background-color: #ce9f45;
}

.mardi header deleted {
  background-color: #b04f46;
}

.mercredi header deleted {
  background-color: #b02a6f;
}

.jeudi header deleted {
  background-color: #682c72;
}

.vendredi header deleted {
  background-color: #353f7c;
}

.samedi header deleted {
  background-color: #61998a;
}

.dimanche header deleted {
  background-color: #e8cf80;
}
</style>
