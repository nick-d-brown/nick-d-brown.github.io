<script>
  import { onMount } from 'svelte';

  let {
    words = [],
    intervalMs = 2200,
    transitionMs = 500,
    direction = 'up',
    gradient = false,
    class: className = '',
    ...rest
  } = $props();

  let i = $state(0);
  const prev = $derived((i - 1 + words.length) % words.length);

  onMount(() => {
    if (!words.length) return;
    const t = setInterval(() => {
      i = (i + 1) % words.length;
    }, intervalMs);
    return () => clearInterval(t);
  });
</script>

<span
  class="pui-roll {direction === 'down' ? 'pui-roll--down' : ''} {gradient ? 'pui-roll--gradient' : ''} {className}"
  style="--pui-roll-ms: {transitionMs}ms"
  {...rest}
>
  <span class="pui-roll__sizer" aria-hidden="true">{words[i]}</span>
  {#each words as word, idx}
    <span
      class="pui-roll__word {idx === i ? 'pui-roll__word--active' : ''} {idx === prev && i !== prev ? 'pui-roll__word--past' : ''}"
      aria-hidden={idx !== i ? 'true' : undefined}
    >
      {word}
    </span>
  {/each}
</span>
