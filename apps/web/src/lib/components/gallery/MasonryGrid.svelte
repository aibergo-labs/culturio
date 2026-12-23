<script lang="ts">
  import { onMount, tick } from 'svelte';
  import type { ArtifactCardView } from '@culturio/db';
  import ArtifactCard from './ArtifactCard.svelte';
  import { revealOnScroll } from '$lib/actions/reveal-on-scroll';
  let {
    items,
    onopen,
    transitionSource = 'gallery'
  }: {
    items: ArtifactCardView[];
    onopen?: (
      event: MouseEvent,
      artifact: ArtifactCardView,
      state: App.PageState
    ) => void | Promise<void>;
    transitionSource?: NonNullable<App.PageState['transitionSource']>;
  } = $props();
  let grid: HTMLElement;
  let observer: ResizeObserver | undefined;
  function layout() {
    if (!grid) return;
    for (const item of grid.children) {
      const element = item as HTMLElement;
      const height = element.getBoundingClientRect().height;
      element.style.gridRowEnd = `span ${Math.ceil(height)}`;
      observer?.observe(element);
    }
  }
  onMount(() => {
    observer = new ResizeObserver(() => requestAnimationFrame(layout));
    observer.observe(grid);
    layout();
    return () => {
      observer?.disconnect();
      observer = undefined;
    };
  });
  $effect(() => {
    items.length;
    tick().then(layout);
  });
</script>

<div class="masonry" bind:this={grid}>
  {#each items as artifact, index (artifact.id)}<div class="cell" use:revealOnScroll={index % 6}>
      <ArtifactCard {artifact} eager={index < 2} {onopen} {transitionSource} />
    </div>{/each}
</div>

<style>
  .masonry {
    --column-gap: 1rem;
    --row-gap: 0.5rem;
    display: grid;
    grid-template-columns: repeat(6, minmax(0, 1fr));
    grid-auto-rows: 1px;
    column-gap: var(--column-gap);
    align-items: start;
  }
  .cell {
    min-width: 0;
    padding-bottom: var(--row-gap);
  }
  @media (max-width: 1350px) {
    .masonry {
      grid-template-columns: repeat(5, minmax(0, 1fr));
    }
  }
  @media (max-width: 1080px) {
    .masonry {
      grid-template-columns: repeat(4, minmax(0, 1fr));
    }
  }
  @media (max-width: 820px) {
    .masonry {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }
  }
  @media (max-width: 600px) {
    .masonry {
      --column-gap: 0.625rem;
      --row-gap: 0.375rem;
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }
  @media (max-width: 330px) {
    .masonry {
      grid-template-columns: 1fr;
    }
  }
</style>
