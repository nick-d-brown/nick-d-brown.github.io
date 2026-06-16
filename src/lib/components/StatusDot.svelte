<script>
  let { color = undefined, static: isStatic = false, class: className = '', style = '', ...rest } = $props();
</script>

<span
  aria-hidden="true"
  class="pui-dot {!isStatic ? 'pui-dot--pulse' : ''} {className}"
  style={color ? `background: ${color}; color: ${color}; ${style}` : style}
  {...rest}
></span>
