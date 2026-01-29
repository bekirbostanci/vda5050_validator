<script setup lang="ts">
import {ref} from 'vue';
import {Menubar, MenubarMenu, MenubarTrigger} from '@/components/ui/menubar';

const emit = defineEmits<{'file-opened': [content: string]}>();

const fileInputRef = ref<HTMLInputElement | null>(null);

const openHelp = () => {
  window.open('https://github.com/bekirbostanci/vda5050_validator', '_blank');
};

const openFileDialog = () => {
  fileInputRef.value?.click();
};

const onFileSelected = (e: Event) => {
  const input = e.target as HTMLInputElement;
  const file = input.files?.[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = () => {
    const content = reader.result;
    if (typeof content === 'string') {
      emit('file-opened', content);
    }
  };
  reader.readAsText(file);
  input.value = '';
};
</script>

<template>
  <Menubar>
    <input
      ref="fileInputRef"
      type="file"
      accept=".json,application/json"
      class="hidden"
      @change="onFileSelected"
    />
    <div class="flex items-center">
      <img src="/vda.svg" alt="logo" class="w-7 h-7" />
    </div>
    <MenubarMenu>
      <MenubarTrigger @click="openFileDialog">Open</MenubarTrigger>
    </MenubarMenu>
    <MenubarMenu>
      <MenubarTrigger>Validate</MenubarTrigger>
    </MenubarMenu>
    <MenubarMenu>
      <MenubarTrigger @click="openHelp">Help</MenubarTrigger>
    </MenubarMenu>
  </Menubar>
</template>
<style scoped>
#top-bar {
  background-color: white;
  z-index: 10;
}

@media (min-width: 768px) {
  .hide-on-desktop {
    display: none;
  }
}

@media (max-width: 767px) {
  .hide-on-mobile {
    display: none;
  }
}
</style>
