<template>
  <UDropdownMenu
    v-slot="{ open }"
    :modal="false"
    :items="[{
      label: 'The Binary Message',
      to: '#rendlesham',
      icon: 'i-lucide-binary'
    }, {
      label: 'The Codex Hypothesis',
      to: '#full-hypothesis',
      icon: 'i-lucide-scroll'
    }, {
      label: 'Statistical Funnel',
      to: '#statistics',
      icon: 'i-lucide-bar-chart'
    }]"
    :content="{ align: 'start' }"
    :ui="{ content: 'min-w-fit' }"
    size="xs"
  >
    <UButton
      label="Explore"
      variant="subtle"
      trailing-icon="i-lucide-chevron-down"
      size="xs"
      class="-mb-[6px] font-semibold rounded-full truncate"
      :class="[open && 'bg-primary/15']"
      :ui="{
        trailingIcon: ['transition-transform duration-200', open ? 'rotate-180' : undefined].filter(Boolean).join(' ')
      }"
    />
  </UDropdownMenu>
</template>
