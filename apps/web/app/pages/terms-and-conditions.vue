<template>
  <NuxtLayout name="default" :breadcrumbs="breadcrumbs">
  <div class="max-w-screen-3xl mx-auto p-5 overflow-x-auto no-preflight" v-html="getHTMLTexts()" />
  </NuxtLayout>
</template>

<script setup lang="ts">
import type { Locale } from '#i18n';

defineI18nRoute({
  locales: process.env.LANGUAGELIST?.split(',') as Locale[],
});

const { data, getLegalTexts } = useLegalInformation();
const { getRobots, setRobotForStaticPage } = useRobots();

definePageMeta({
  layout: false,
  pageType: 'static',
});
const { setPageMeta } = usePageMeta();

const icon = 'page';
setPageMeta(t('legal.termsAndConditions'), icon);
const breadcrumbs = usePageBreadcrumbs(() => t('legal.termsAndConditions'), paths.termsAndConditions);

await getLegalTexts({
  type: 'TermsConditions',
});

const getHTMLTexts = () => {
  return data.value.htmlText ?? '';
};

await getRobots();
setRobotForStaticPage('TermsAndConditions');
</script>
