<script lang="ts">
  import type { Snippet } from 'svelte';

  interface Props {
    id?: string;
    mini?: boolean;
    onclick?: () => void;
    label: string;
    children: Snippet;
  }

  let { id, mini = false, onclick, label, children }: Props = $props();

  const entryClass = $derived(mini ? 'ytd-mini-guide-entry-renderer' : 'ytd-guide-entry-renderer');
  let feedback: HTMLSpanElement;

  function updateHoverLightPosition({ clientX, clientY }: PointerEvent) {
    const { left, top, width, height } = feedback.getBoundingClientRect();

    if (!width || !height) return;

    feedback.style.setProperty('--light-x', `${((clientX - left) / width) * 100}%`);
    feedback.style.setProperty('--light-y', `${((clientY - top) / height) * 100}%`);
  }
</script>

<div
  {id}
  class={mini
    ? 'smart-tv-mini-guide ytd-mini-guide-renderer'
    : 'container ytd-guide-section-renderer'}
>
  <button
    id="endpoint"
    class={['yt-simple-endpoint', mini ? 'smart-tv-mini-button' : 'smart-tv-button', entryClass]}
    type="button"
    title={label}
    aria-label={label}
    {onclick}
    onpointermove={updateHoverLightPosition}
  >
    <div class={['guide-icon', entryClass]}>
      <span class="yt-icon-shape yt-icon yt-spec-icon-shape">
        {@render children()}
      </span>
    </div>
    <span class={['title', entryClass]}>{label}</span>
    <span bind:this={feedback} class="feedback ytLightTouchFeedbackShapeHost" aria-hidden="true">
      <span class="ytLightTouchFeedbackShapeHoverLight"></span>
    </span>
  </button>
</div>

<style lang="scss">
  button {
    --ytstv-guide-hover-color: rgba(0, 0, 0, 0.05);

    background: transparent;
    color: inherit;
    border: none;
    font: inherit;
    cursor: pointer;
    width: 100%;
    position: relative;
    contain: paint;
  }

  :global(html[dark]) button {
    --ytstv-guide-hover-color: rgba(255, 255, 255, 0.1);
  }

  .guide-icon {
    display: flex;
    width: 24px;
    height: 24px;
    flex-shrink: 0;
  }

  // Override YouTube's #endpoint rules that suppress the keyboard focus ring.
  button#endpoint.yt-simple-endpoint:focus-visible {
    outline: 1px auto;
    outline-color: -webkit-focus-ring-color;
    outline-offset: 0;

    &:not(:hover) {
      background-color: transparent;
    }

    &.smart-tv-mini-button {
      outline-offset: 1px;
    }
  }

  .feedback {
    display: none;
    position: absolute;
    inset: 0;
    border-radius: inherit;
    overflow: hidden;
    pointer-events: none;

    .ytLightTouchFeedbackShapeHoverLight {
      pointer-events: none;
      width: 100px;
      height: 100px;
      left: var(--light-x, 50%);
      top: var(--light-y, 50%);
    }
  }

  // YouTube's hover rule targets the feedback layer, which ignores pointer events.
  button:hover .ytLightTouchFeedbackShapeHoverLight {
    opacity: 0.2;
  }

  .container {
    width: calc(100% - 12px);
  }

  .smart-tv-button {
    padding: 0 12px;

    .title {
      text-align: start;
    }
  }

  // The full guide exposes layout flags on neighboring entries, not on the list.
  :global(#items:has(> ytd-guide-entry-renderer[brand-style])) .smart-tv-button {
    border-radius: 9999px;

    &:hover,
    &:focus {
      background-color: transparent;
    }

    .feedback {
      display: block;

      &::before {
        content: '';
        position: absolute;
        inset: 0;
        background-color: var(--ytstv-guide-hover-color);
        opacity: 0;
        transition: opacity 400ms cubic-bezier(0.25, 1, 0.8, 1);
      }
    }

    &:hover .feedback::before {
      opacity: 1;
    }
  }

  .smart-tv-mini-button {
    padding: 16px 0 14px;
    border-radius: 10px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;

    &:hover {
      background-color: var(--ytstv-guide-hover-color);
    }
  }

  :global(ytd-mini-guide-renderer[no-labels]) .smart-tv-mini-button {
    .title {
      display: none;
    }

    .guide-icon {
      margin: 0;
    }
  }

  :global(ytd-mini-guide-renderer[rail]) .smart-tv-mini-button {
    height: 40px;
    padding: 0;
    border-radius: 9999px;

    .feedback {
      display: block;
    }
  }

  @media (prefers-reduced-motion: no-preference) {
    :global(#items:has(> ytd-guide-entry-renderer[hover-grow])) .smart-tv-button {
      $hover-scale: 1.03;

      --icon-center: var(--ytd-guide-entry-icon-center, 24px);
      transform-origin: var(--icon-center) center;
      // Allow the centered hover background to extend past the scaled button.
      overflow-clip-margin: 3px;

      &,
      .guide-icon,
      .feedback {
        transition: scale 100ms cubic-bezier(0.4, 0, 0, 1);
      }

      .feedback {
        transition-property: translate;
      }

      &:hover .guide-icon {
        scale: 1.06;
        transition-duration: 150ms;
      }

      &:hover:not(:active) {
        scale: $hover-scale;
        transition-duration: 150ms;

        .feedback {
          // Keep the background centered while the button scales around the icon.
          translate: calc((var(--icon-center) - 50%) * ($hover-scale - 1) / $hover-scale) 0;
          transition-duration: 150ms;
        }
      }
    }
  }
</style>
