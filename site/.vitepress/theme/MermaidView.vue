<script setup>
// Renders a ```mermaid block in the browser. prepare.mjs turns each block into
// <MermaidView code="<uri-encoded source>" />; Redocly renders the same blocks natively.
import { onMounted, ref, watch } from 'vue';
import { useData } from 'vitepress';

const props = defineProps({ code: { type: String, required: true } });
const el = ref(null);
const failed = ref(false);
const { isDark } = useData();
let seq = 0;

async function render() {
  const { default: mermaid } = await import('mermaid');
  // Labels are measured at render time: wait for the page font, or the boxes come out too small.
  await document.fonts.ready;
  mermaid.initialize({
    startOnLoad: false,
    securityLevel: 'strict',
    theme: isDark.value ? 'dark' : 'default',
    fontFamily: getComputedStyle(el.value).fontFamily,
    htmlLabels: false,
    markdownAutoWrap: false,
    flowchart: { useMaxWidth: true, htmlLabels: false, wrappingWidth: 600, curve: 'basis' },
  });
  try {
    seq += 1;
    const id = `mmd-${Math.random().toString(36).slice(2)}-${seq}`;
    const { svg } = await mermaid.render(id, decodeURIComponent(props.code));
    el.value.innerHTML = svg;
    failed.value = false;
  } catch (err) {
    failed.value = true;
    console.error('mermaid', err);
  }
}

onMounted(render);
watch(isDark, render);
</script>

<template>
  <div class="sb-mermaid">
    <div ref="el" />
    <pre v-if="failed"><code>{{ decodeURIComponent(code) }}</code></pre>
  </div>
</template>

<style scoped>
.sb-mermaid {
  margin: 20px 0;
  padding: 16px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  background: var(--vp-c-bg-soft);
  overflow-x: auto;
}
.sb-mermaid :deep(svg) {
  display: block;
  margin: 0 auto;
  max-width: 100%;
  height: auto;
}
</style>
