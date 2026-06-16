<script>
  import { onMount } from 'svelte';

  let {
    target,
    durationMs = 1800,
    from = 0,
    ease = (t) => 1 - Math.pow(1 - t, 3),
    format = (n) => n.toLocaleString(),
    class: className = '',
    ...rest
  } = $props();

  let value = $state(from);

  onMount(() => {
    let raf = 0;
    const start = performance.now();
    const step = (now) => {
      const t = Math.min(1, (now - start) / durationMs);
      value = Math.floor(from + (target - from) * ease(t));
      if (t < 1) raf = requestAnimationFrame(step);
    };
    raf = requestAnimationFrame(step);
    return () => cancelAnimationFrame(raf);
  });
</script>

<span class="pui-stat {className}" {...rest}>{format(value)}</span>
