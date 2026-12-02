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
import { WifiOff } from '@lucide/vue'
</script>

<template>
  <div class="error-state">
    <span class="backround-badge">
      <WifiOff class="error-state__icon" />
    </span>
    <h2 class="error-state__title">
      Le menu n'a pas pu être chargé.
    </h2>
    <p class="error-state__hint">
      Vérifiez votre connexion internet, puis réessayez.
    </p>
  </div>
</template>

<style scoped>
.error-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 2.5rem 1rem;
}

.error-state__icon {
  width: 1.75rem;
  height: 1.75rem;
  color: red;
}

.error-state__title {
  margin-top: 1rem;
  font-size: 1rem;
  font-weight: 700;
  color: midnightblue;
}

.error-state__hint {
  margin-top: 0.25rem;
  max-width: 24rem;
  font-size: 0.875rem;
  color: oklch(0.45 0.022 258);
}

.backround-badge {
  display: grid;
  place-items: center;
  width: 3.5rem;
  height: 3.5rem;
  border-radius: 50%;
  background-color: oklch(0.955 0.025 22);
}
</style>
