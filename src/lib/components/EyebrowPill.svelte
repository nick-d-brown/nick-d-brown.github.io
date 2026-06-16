<script>
  import StatusDot from './StatusDot.svelte';
  let { icon = undefined, statusColor = undefined, class: className = '', children, ...rest } = $props();
</script>

<span class="pui-eyebrow {className}" {...rest}>
  {#if icon === false}
    <!-- no icon -->
  {:else if icon !== undefined}
    {@render icon()}
  {:else}
    <StatusDot color={statusColor} />
  {/if}
  <span>{@render children?.()}</span>
</span>
