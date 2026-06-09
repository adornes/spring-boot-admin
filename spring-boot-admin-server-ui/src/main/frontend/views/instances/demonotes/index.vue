<!--
  - Copyright 2014-2026 the original author or authors.
  -
  - Licensed under the Apache License, Version 2.0 (the "License");
  - you may not use this file except in compliance with the License.
  - You may obtain a copy of the License at
  -
  -     http://www.apache.org/licenses/LICENSE-2.0
  -
  - Unless required by applicable law or agreed to in writing, software
  - distributed under the License is distributed on an "AS IS" BASIS,
  - WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  - See the License for the specific language governing permissions and
  - limitations under the License.
  -->

<template>
  <sba-instance-section :loading="false">
    <sba-panel :title="$t('instances.demonotes.panel.title')">
      <p class="text-gray-600 dark:text-gray-300 mb-4">
        {{ $t('instances.demonotes.panel.intro') }}
      </p>

      <h3 class="text-lg font-semibold mb-2">
        {{ $t('instances.demonotes.panel.objectives.title') }}
      </h3>
      <ul class="list-disc list-inside space-y-1 mb-6 text-gray-700 dark:text-gray-200">
        <li v-for="(item, index) in objectives" :key="index">
          {{ item }}
        </li>
      </ul>

      <h3 class="text-lg font-semibold mb-2">
        {{ $t('instances.demonotes.panel.highlights.title') }}
      </h3>
      <ul class="list-disc list-inside space-y-1 mb-6 text-gray-700 dark:text-gray-200">
        <li v-for="(item, index) in highlights" :key="index">
          {{ item }}
        </li>
      </ul>

      <h3 class="text-lg font-semibold mb-2">
        {{ $t('instances.demonotes.panel.tips.title') }}
      </h3>
      <ul class="list-disc list-inside space-y-1 text-gray-700 dark:text-gray-200">
        <li v-for="(item, index) in tips" :key="index">
          {{ item }}
        </li>
      </ul>
    </sba-panel>
  </sba-instance-section>
</template>

<script>
import Instance from '@/services/instance';
import { VIEW_GROUP } from '@/views/ViewGroup';
import SbaInstanceSection from '@/views/instances/shell/sba-instance-section';

export default {
  components: { SbaInstanceSection },
  props: {
    instance: {
      type: Instance,
      required: true,
    },
  },
  computed: {
    objectives() {
      return this.$tm('instances.demonotes.panel.objectives.items');
    },
    highlights() {
      return this.$tm('instances.demonotes.panel.highlights.items');
    },
    tips() {
      return this.$tm('instances.demonotes.panel.tips.items');
    },
  },
  install({ viewRegistry }) {
    viewRegistry.addView({
      name: 'instances/demonotes',
      parent: 'instances',
      path: 'demonotes',
      label: 'instances.demonotes.label',
      group: VIEW_GROUP.INSIGHTS,
      component: this,
      order: 200,
      isEnabled: () => true,
    });
  },
};
</script>
