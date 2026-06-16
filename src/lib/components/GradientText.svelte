<script>
  let { static: isStatic = false, as: tag = 'span', class: className = '', children, ...rest } = $props();
</script>

<svelte:element
  this={tag}
  class="pui-gradient-text {!isStatic ? 'pui-gradient-text--animate' : ''} {className}"
  {...rest}
>
  {@render children?.()}
</svelte:element>
