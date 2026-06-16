<script>
  let { breathing = false, glowOnHover = true, class: className = '', children, ...rest } = $props();
</script>

<article
  class="pui-glass-card {breathing ? 'pui-glass-card--breathing' : ''} {glowOnHover ? 'pui-glass-card--glow-hover' : ''} {className}"
  {...rest}
>
  {@render children?.()}
</article>
