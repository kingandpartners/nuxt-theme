<template>
  <picture v-if="image">
    <source
      v-for="(source, index) in imageSources"
      :key="`image-source-${index}`"
      :media="source.media"
      :srcset="source.src"
      :sizes="source.sizes"
    >

    <img
      :src="image?.url"
      :srcset="responsiveSrcset || undefined"
      :sizes="responsiveSrcset ? sizes : undefined"
      :alt="image?.alt"
      :class="modifierClass ? `${modifierClass}__img` : 'img'"
      :width="image?.width"
      :height="image?.height"
      :loading="loading"
    >
  </picture>
</template>

<script setup>
const props = defineProps({
  image: {
    type: Object,
    required: true,
  },

  tabletImage: {
    type: Object,
  },

  mobileImage: {
    type: Object,
  },

  desktopBreakpoint: {
    type: String,
    default: '(min-width: 1024px)',
  },

  tabletBreakpoint: {
    type: String,
    default: '(min-width: 768px)',
  },

  mobileBreakpoint: {
    type: String,
    default: '(max-width: 767px)',
  },

  loading: {
    type: String,
    default: 'lazy',
  },

  modifierClass: {
    type: String,
    default: '',
  },

  // How wide the image displays, as an HTML `sizes` value, for example
  // '(min-width: 1024px) 445px, 100vw'. When set, desktop gets a srcset of the
  // WordPress renditions and the browser picks the smallest that fits. Leave it
  // empty to keep serving the original upload on desktop (e.g. full-bleed heroes).
  sizes: {
    type: String,
    default: '',
  },
});

// WordPress renditions the image payload carries, each with a `${name}-width`.
const RENDITIONS = ['medium', 'medium_large', 'large', '1536x1536', '2048x2048'];

const isSingleImage = computed(() => {
  const { tabletImage, mobileImage } = props;
  return !(tabletImage || mobileImage);
});

// Width-descriptor srcset of the renditions plus the original. WordPress hands
// back the original's URL and width for sizes it did not generate (small
// uploads), so drop repeated URLs and widths.
const responsiveSrcset = computed(() => {
  const { image, sizes } = props;
  if (!sizes || !image) return '';

  const candidates = [
    ...RENDITIONS.map((name) => ({ url: image.sizes?.[name], width: Number(image.sizes?.[`${name}-width`]) })),
    { url: image.url, width: Number(image.width) },
  ].filter(({ url, width }) => url && width > 0);

  const seenUrls = new Set();
  const seenWidths = new Set();
  return candidates
    .sort((a, b) => a.width - b.width)
    .filter(({ url, width }) => {
      if (seenUrls.has(url) || seenWidths.has(width)) return false;
      seenUrls.add(url);
      seenWidths.add(width);
      return true;
    })
    .map(({ url, width }) => `${url} ${width}w`)
    .join(', ');
});

const imageSources = computed(() => {
  const sources = [{
    media: props.desktopBreakpoint,
    src: responsiveSrcset.value || props.image?.url,
    sizes: responsiveSrcset.value ? props.sizes : undefined,
  }];

  if (isSingleImage.value) {
    if (props.image?.sizes?.large) sources.push({ media: props.tabletBreakpoint, src: props.image?.sizes?.large });
    if (props.image?.sizes?.medium_large) sources.push({ media: props.mobileBreakpoint, src: props.image?.sizes?.medium_large });
  }

  if (props.tabletImage) sources.push({ media: props.tabletBreakpoint, src: props.tabletImage?.url });
  if (props.mobileImage) sources.push({ media: props.mobileBreakpoint, src: props.mobileImage?.url });

  return sources;
});
</script>
