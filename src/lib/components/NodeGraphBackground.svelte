<script>
  import { onMount } from 'svelte';

  let {
    density = 70,
    speed = 0.4,
    linkDistance = 140,
    colors = ['#a78bfa', '#f0abfc', '#67e8f9'],
    linkColor = '#7c3aed',
    hoverDistance = 200,
    hoverGravity = 0.005,
    hoverBrighten = 0.8,
    baseOpacity = 0.45,
    overscan = 80,
    class: className = '',
    ...rest
  } = $props();

  let host;
  let canvas;

  onMount(() => {
    if (!host || !canvas) return;
    const ctx = canvas.getContext('2d');
    if (!ctx) return;

    let width = 0, height = 0, dpr = 1;
    const mouse = { x: -9999, y: -9999 };
    let raf = 0;
    let nodes = [];

    const seed = () => {
      const wMin = -overscan, wMax = width + overscan;
      const hMin = -overscan, hMax = height + overscan;
      nodes = Array.from({ length: density }, () => ({
        x: wMin + Math.random() * (wMax - wMin),
        y: hMin + Math.random() * (hMax - hMin),
        vx: (Math.random() - 0.5) * speed * 2,
        vy: (Math.random() - 0.5) * speed * 2,
        r: 1 + Math.random() * 1.6,
        color: colors[Math.floor(Math.random() * colors.length)],
      }));
    };

    const resize = () => {
      const rect = host.getBoundingClientRect();
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      width = rect.width; height = rect.height;
      canvas.width = width * dpr; canvas.height = height * dpr;
      canvas.style.width = `${width}px`; canvas.style.height = `${height}px`;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      seed();
    };

    const withAlpha = (color, a) => {
      if (color.startsWith('#')) {
        let r, g, b;
        if (color.length === 4) {
          r = parseInt(color[1] + color[1], 16);
          g = parseInt(color[2] + color[2], 16);
          b = parseInt(color[3] + color[3], 16);
        } else {
          r = parseInt(color.slice(1, 3), 16);
          g = parseInt(color.slice(3, 5), 16);
          b = parseInt(color.slice(5, 7), 16);
        }
        return `rgba(${r},${g},${b},${a})`;
      }
      return color;
    };

    const tick = () => {
      ctx.clearRect(0, 0, width, height);
      const worldLeft = -overscan, worldRight = width + overscan;
      const worldTop = -overscan, worldBottom = height + overscan;
      const mouseInside = mouse.x > -9000;

      for (const n of nodes) {
        n.x += n.vx; n.y += n.vy;
        if (n.x < worldLeft || n.x > worldRight) n.vx *= -1;
        if (n.y < worldTop || n.y > worldBottom) n.vy *= -1;
        if (hoverDistance > 0 && hoverGravity > 0 && mouseInside) {
          const dx = mouse.x - n.x, dy = mouse.y - n.y;
          const d = Math.hypot(dx, dy);
          if (d < hoverDistance) {
            const pull = (1 - d / hoverDistance) * hoverGravity;
            n.x += dx * pull; n.y += dy * pull;
          }
        }
      }

      const brighten = (px, py) => {
        if (!mouseInside || hoverDistance <= 0 || hoverBrighten <= 0) return 0;
        const d = Math.hypot(mouse.x - px, mouse.y - py);
        if (d >= hoverDistance) return 0;
        return (1 - d / hoverDistance) * hoverBrighten;
      };

      ctx.lineWidth = 1;
      for (let i = 0; i < nodes.length; i++) {
        for (let j = i + 1; j < nodes.length; j++) {
          const a = nodes[i], b = nodes[j];
          const dlink = Math.hypot(a.x - b.x, a.y - b.y);
          if (dlink < linkDistance) {
            const lengthAlpha = 1 - dlink / linkDistance;
            const midBoost = brighten((a.x + b.x) / 2, (a.y + b.y) / 2);
            const alpha = Math.min(1, lengthAlpha * baseOpacity + midBoost * lengthAlpha);
            ctx.strokeStyle = withAlpha(linkColor, alpha);
            ctx.beginPath(); ctx.moveTo(a.x, a.y); ctx.lineTo(b.x, b.y); ctx.stroke();
          }
        }
      }

      for (const n of nodes) {
        const boost = brighten(n.x, n.y);
        const alpha = Math.min(1, baseOpacity + boost);
        ctx.fillStyle = withAlpha(n.color, alpha);
        ctx.beginPath(); ctx.arc(n.x, n.y, n.r, 0, Math.PI * 2); ctx.fill();
      }
      raf = requestAnimationFrame(tick);
    };

    const onMove = (e) => {
      const rect = host.getBoundingClientRect();
      mouse.x = e.clientX - rect.left;
      mouse.y = e.clientY - rect.top;
    };
    const onLeave = () => { mouse.x = -9999; mouse.y = -9999; };

    const ro = new ResizeObserver(resize);
    ro.observe(host);
    resize();
    host.addEventListener('mousemove', onMove);
    host.addEventListener('mouseleave', onLeave);
    raf = requestAnimationFrame(tick);

    return () => {
      cancelAnimationFrame(raf);
      ro.disconnect();
      host.removeEventListener('mousemove', onMove);
      host.removeEventListener('mouseleave', onLeave);
    };
  });
</script>

<div bind:this={host} aria-hidden="true" class="pui-node-graph {className}" {...rest}>
  <canvas bind:this={canvas}></canvas>
</div>
