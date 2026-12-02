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
import type { Day } from '@/types/Day'
import { computed } from 'vue'
import MenuChoixPlat from '@/components/MenuChoixPlat.vue'

const props = defineProps({
  day: {
    type: Object,
    required: true,
    validator: (obj: Day) => (obj.typeVide
      ? true
      : Array.isArray(obj.destinations) && obj.destinations.length > 0),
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
})

const dayOfMonth = computed(() => {
  if (!props.day.date)
    return ''

  return props.day.date.split('/')[0]
})
</script>

<template>
  <article
    id="menujour"
    class="day"
    :class="[day.jour]"
  >
    <header>
      <span class="name">{{ day.jour }}</span>
      <div>
        <span class="date">{{ dayOfMonth }}</span>
      </div>
    </header>
    <article
      v-for="(meal) in day.destinations"
      :key="meal.name"
      class="service"
      :class="[{ vide: meal.typeVide }]"
    >
      <header>
        <span>{{ meal.name }}</span>
      </header>
      <ul>
        <li
          v-for="(course) in meal.menu"
          :key="course.rank"
          class="partie"
          :class="[`rank${course.rank}`,
                   { vide: course.typeVide }]"
        >
          <MenuChoixPlat
            v-if="course.choix[0]"
            :course="course"
            :gem-rcn-data="gemRcnData"
            :display-modal="displayModal"
            :url-img="urlImg"
            :nb-plats="course.nbPlats"
          />
        </li>
      </ul>
    </article>
    <footer>&nbsp;</footer>
  </article>
</template>

<style scoped lang='scss'>
article#menujour {
  border-left: 1px solid #e1e1e1;
  border-right: 1px solid #e1e1e1;
  margin-top: 0;

  article.service {
    > ul {
      overflow: hidden;
    }

    > header {
      color: white;
      font-size: 16px;
    }
  }

  li.vide {
    header {
      background-color: white;
    }

    &.vide0 {
      display: none;
    }
  }

  span,
  .choix div {
    display: table;
    margin: auto;

    > span {
      cursor: pointer;
      display: inline-block;

      &.color {
        width: 1em;
        height: 1em;
        border-radius: 0.5em;
      }
    }
  }

  header {
    padding-top: 4px;
    padding-bottom: 4px;
  }

  > header {
    > span {
      font-size: 16px;
      font-weight: bold;

      &.name {
        text-transform: capitalize;
      }
    }
  }

  article.service {
  }

  ul {
    padding: 0;
    margin: 0;
  }

  li.partie {
    font-size: 14px;
    list-style-type: none;

    > span {
      font-weight: bold;
    }

    span {
      height: 1em;
      margin-top: 0;
      margin-top: 0;
    }

    li.choix {
      margin-top: 0.5em;
      height: 1em;
      list-style-type: none;
    }
  }
}

.vide {
  .vide0 {
    display: none;
  }
}

.service.vide {
  span {
    color: transparent;
  }

  &.vide0 {
    display: none;
  }
}

.lundi {
  .service > header,
  footer {
    background-color: #ce9f45;
  }
}

.mardi {
  .service > header,
  footer {
    background-color: #b04f46;
  }
}

.mercredi {
  .service > header,
  footer {
    background-color: #b02a6f;
  }
}

.jeudi {
  .service > header,
  footer {
    background-color: #682c72;
  }
}

.vendredi {
  .service > header,
  footer {
    background-color: #353f7c;
  }
}

.samedi {
  .service > header,
  footer {
    background-color: #61998a;
  }
}

.dimanche {
  .service > header,
  footer {
    background-color: #e8cf80;
  }
}

footer {
  max-height: 1em;
  display: block;
}
</style>
