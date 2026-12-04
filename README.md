[模型particle-castle.html](https://github.com/user-attachments/files/35878755/particle-castle.html)
<html lang="zh-CN" data-trae-theme="light"><head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>粒子弧线城堡 · Particle Castle</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box}
  html,body{height:100%;overflow:hidden;background:#000}
  body{-webkit-tap-highlight-color:transparent;cursor:grab;touch-action:none;user-select:none}

  #scene{
    position:fixed;inset:0;overflow:hidden;
    perspective:1500px;perspective-origin:50% 55%;
    background:#000;
  }

  #world{
    position:absolute;inset:0;
    transform-style:preserve-3d;
    will-change:transform;
  }
  #float{
    position:absolute;inset:0;
    transform-style:preserve-3d;
    animation:float 18s ease-in-out infinite;
  }
  @keyframes float{
    0%,100%{transform:translate3d(0,-10px,0)}
    50%    {transform:translate3d(0,12px,0)}
  }

  .layer{
    position:absolute;inset:-8%;
    transform-style:preserve-3d;
    pointer-events:none;
  }

  #stars{transform:translateZ(-260px) scale(1.22)}
  .star{
    position:absolute;border-radius:50%;background:#e6efff;
    animation-name:twinkle;animation-timing-function:ease-in-out;animation-iteration-count:infinite;
  }
  @keyframes twinkle{0%,100%{opacity:.08}50%{opacity:.9}}

  .stage{transform:translateZ(0)}
  #castle{display:block;width:100%;height:100%}
</style>
<style data-trae-edit-ui="true" id="trae-previewer-tools-styles">:root {
  --trae-layer-image-download: 89990;
  --trae-layer-browser-inspect-overlay: 90000;
  --trae-layer-browser-inspect-highlight: 90010;
  --trae-layer-browser-inspect-action: 90020;
  --trae-layer-text-selection-action: 90030;
  --trae-layer-edit-tooltip: 100095;
}
:root,
[data-trae-theme='dark'] {
  --trae-bg-base-default: #171717;
  --trae-bg-menu: #222427;
  --trae-bg-overlay-l1: rgba(255, 255, 255, 0.04);
  --trae-bg-overlay-l2: rgba(255, 255, 255, 0.08);
  --trae-bg-overlay-l3: rgba(255, 255, 255, 0.12);
  --trae-bg-overlay-l4: rgba(255, 255, 255, 0.16);
  --trae-bg-invert: #f5f9fe;
  --trae-bg-invert-hover: #e8ecf0;
  --trae-bg-invert-active: #dce0e4;
  --trae-bg-invert-disabled: rgba(224, 226, 242, 0.12);
  --bg-bg-brand-disabled: rgba(75, 63, 227, 0.35);
  --bg-bg-brand-popup: rgba(106, 111, 255, 0.15);
  --trae-border-l1: #e0e2f217;
  --trae-border-l2: rgba(255, 255, 255, 0.12);
  --trae-border-l3: rgba(255, 255, 255, 0.08);
  --trae-border-neutral-l3: rgba(229, 229, 229, 0.20);
  --trae-border-brand: #6a6fff;
  --trae-text-default: #f5f9fe;
  --trae-text-default-hover: #f5f9fe;
  --trae-text-default-active: #f5f9fe;
  --trae-text-secondary: rgba(245, 249, 254, 0.5);
  --trae-text-tertiary: rgba(245, 249, 254, 0.4);
  --trae-text-disabled: #666b75;
  --trae-text-onaccent: #222427;
  --trae-icon-default: #f5f9fe;
  --trae-icon-secondary: rgba(245, 249, 254, 0.5);
  --trae-icon-brand: #6a6fff;
  --icon-icon-brand: var(--trae-icon-brand);
  --trae-icon-onaccent: #222427;
  --trae-status-success: #22c55e;
  --trae-status-primary: #3b82f6;
  --trae-status-primary-default: #387bff;
  --trae-status-primary-surface-l1: rgba(53, 121, 255, 0.18);
  --trae-status-success-default: #33c192;
  --trae-status-success-surface-l1: rgba(0, 165, 110, 0.18);
  --trae-status-error-default: #f65a5a;
  --trae-status-error-surface-l1: rgba(246, 70, 70, 0.18);
  --trae-annotation-marker-bg: #4b3fe3;
  --trae-annotation-marker-text: #ffffff;
  --trae-annotation-region-border: var(--trae-status-primary-default);
  --trae-region-outside-mask-bg: rgba(0, 0, 0, 0.32);
  --trae-panel-shadow: 0px 6px 24px -1px rgba(0, 0, 0, 0.16);
  --trae-floating-shadow: 0px 2px 8px 0px rgba(0, 0, 0, 0.2);
  --trae-shadow-elevation-50: 0 1px 2px -1px rgba(0, 0, 0, 0.45);
  --text-text-default: var(--trae-text-default);
  --text-text-onaccent: var(--trae-text-onaccent);
  --bg-bg-menu: var(--trae-bg-menu);
  --bg-bg-white: var(--trae-bg-menu);
  --bg-bg-invert: var(--trae-bg-invert);
  --bg-bg-invert-disabled: var(--trae-bg-invert-disabled);
  --bg-bg-overlay-l1: var(--trae-bg-overlay-l1);
  --bg-bg-overlay-l2: var(--trae-bg-overlay-l2);
  --bg-bg-overlay-l3: var(--trae-bg-overlay-l3);
  --border-border-neutral-l1: var(--trae-border-l1);
  --border-border-brand: var(--trae-border-brand);
  --border-border-brand-half: rgba(106, 111, 255, 0.4);
  --status-error-default: var(--trae-status-error-default);
  --status-error-surface-l1: var(--trae-status-error-surface-l1);
  --radius-radius-md-12: 12px;
  --spacers-spacer-0: 0;
  --spacers-spacer-6: 6px;
}

[data-trae-theme='light'] {
  --trae-bg-base-default: #fafafa;
  --trae-bg-menu: #ffffff;
  --trae-bg-overlay-l1: rgba(0, 0, 0, 0.04);
  --trae-bg-overlay-l2: rgba(0, 0, 0, 0.06);
  --trae-bg-overlay-l3: rgba(0, 0, 0, 0.08);
  --trae-bg-overlay-l4: rgba(0, 0, 0, 0.12);
  --trae-bg-invert: #1f2328;
  --trae-bg-invert-hover: #32383f;
  --trae-bg-invert-active: #444d56;
  --trae-bg-invert-disabled: rgba(115, 115, 115, 0.20);
  --bg-bg-brand-disabled: rgba(75, 63, 227, 0.22);
  --bg-bg-brand-popup: rgba(170, 183, 255, 0.36);
  --trae-border-l1: rgba(0, 0, 0, 0.1);
  --trae-border-l2: rgba(0, 0, 0, 0.12);
  --trae-border-l3: rgba(0, 0, 0, 0.08);
  --trae-border-neutral-l3: rgba(115, 115, 115, 0.36);
  --trae-border-brand: #4b3fe3;
  --trae-text-default: #1f2328;
  --trae-text-default-hover: #111214;
  --trae-text-default-active: #111214;
  --trae-text-secondary: rgba(31, 35, 40, 0.5);
  --trae-text-tertiary: rgba(31, 35, 40, 0.4);
  --trae-text-disabled: #a1a1a1;
  --trae-text-onaccent: #ffffff;
  --trae-icon-default: #1f2328;
  --trae-icon-secondary: rgba(31, 35, 40, 0.5);
  --trae-icon-brand: #4b3fe3;
  --icon-icon-brand: var(--trae-icon-brand);
  --trae-icon-onaccent: #ffffff;
  --trae-status-success: #22c55e;
  --trae-status-primary: #3b82f6;
  --trae-status-primary-default: #2f74ff;
  --trae-status-primary-surface-l1: rgba(47, 116, 255, 0.12);
  --trae-status-success-default: #15a877;
  --trae-status-success-surface-l1: rgba(64, 176, 139, 0.12);
  --trae-status-error-default: #e8463a;
  --trae-status-error-surface-l1: rgba(232, 70, 58, 0.12);
  --trae-annotation-marker-bg: #4b3fe3;
  --trae-annotation-marker-text: #ffffff;
  --trae-annotation-region-border: var(--trae-status-primary-default);
  --trae-region-outside-mask-bg: rgba(0, 0, 0, 0.18);
  --trae-panel-shadow: 0px 6px 24px -1px rgba(24, 24, 24, 0.06);
  --trae-floating-shadow: 0px 2px 8px 0px rgba(24, 24, 24, 0.2);
  --trae-shadow-elevation-50: 0 1px 2px -1px rgba(24, 24, 24, 0.08);
  --text-text-default: var(--trae-text-default);
  --text-text-onaccent: var(--trae-text-onaccent);
  --bg-bg-menu: var(--trae-bg-menu);
  --bg-bg-white: var(--trae-bg-menu);
  --bg-bg-invert: var(--trae-bg-invert);
  --bg-bg-invert-disabled: var(--trae-bg-invert-disabled);
  --bg-bg-overlay-l1: var(--trae-bg-overlay-l1);
  --bg-bg-overlay-l2: var(--trae-bg-overlay-l2);
  --bg-bg-overlay-l3: var(--trae-bg-overlay-l3);
  --border-border-neutral-l1: var(--trae-border-l1);
  --border-border-brand: var(--trae-border-brand);
  --border-border-brand-half: rgba(75, 63, 227, 0.4);
  --status-error-default: var(--trae-status-error-default);
  --status-error-surface-l1: var(--trae-status-error-surface-l1);
  --radius-radius-md-12: 12px;
  --spacers-spacer-0: 0;
  --spacers-spacer-6: 6px;
}

@keyframes trae-spin {
  to {
    transform: rotate(360deg);
  }
}

@keyframes trae-edit-bar-enter {
  from {
    opacity: 0;
    transform: translateY(-4px) scale(0.98);
  }

  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@keyframes trae-edit-bar-leave {
  from {
    opacity: 1;
    transform: translateY(0) scale(1);
  }

  to {
    opacity: 0;
    transform: translateY(-4px) scale(0.98);
  }
}

@keyframes trae-edit-panel-leave {
  from {
    opacity: 1;
    transform: translateY(0) scale(1);
  }

  to {
    opacity: 0;
    transform: translateY(-4px) scale(0.98);
  }
}

.trae-edit-mode-active:not(.trae-edit-mode-dragging) body *:not([data-trae-edit-ui]):not([data-trae-edit-ui] *) {
  transition: none !important;
  animation-play-state: paused !important;
}

.trae-edit-mode-reorder-hit-test [data-trae-edit-ui]:not(.trae-edit-pointer-shield):not(.trae-edit-panel),
.trae-edit-mode-reorder-hit-test [data-trae-edit-ui]:not(.trae-edit-pointer-shield):not(.trae-edit-panel) * {
  pointer-events: none !important;
}

.trae-browser-inspect-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: var(--trae-layer-browser-inspect-overlay);
  pointer-events: auto;
  background: transparent;
}

.trae-browser-inspect-highlight-box {
  position: absolute;
  top: 0;
  left: 0;
  z-index: var(--trae-layer-browser-inspect-highlight);
  display: none;
}

.trae-browser-inspect-highlight-tag {
  position: absolute;
  left: 0px;
  top: 0px;
  height: 18px;
  padding: 0 6px;
  box-sizing: border-box;
  border-radius: 4px;
  background-color: var(--trae-status-success-default);
  color: var(--trae-text-onaccent);
  font-size: 12px;
  font-weight: 400;
  display: none;
  align-items: center;
  z-index: var(--trae-layer-browser-inspect-action);
}

.trae-browser-inspect-highlight-box-show {
  display: flex;
}

.trae-browser-inspect-highlight-tag.trae-browser-inspect-highlight-box-show {
  display: none;
}

.trae-browser-inspect-select-button.trae-browser-inspect-highlight-box-show {
  display: block !important;
}

.trae-browser-inspect-select-button {
  position: absolute;
  top: 0;
  left: 0;
  display: none;
  z-index: var(--trae-layer-browser-inspect-action);
}

.trae-browser-inspect-select-highlight-box {
  background: transparent !important;
}

.trae-browser-inspect-select-highlight-box .trae-browser-inspect-highlight-tag {
  background-color: var(--trae-status-success-default);
}

.trae-add-to-chat-card,
.trae-add-to-chat-card *,
.trae-add-to-chat-card *::before,
.trae-add-to-chat-card *::after {
  box-sizing: border-box !important;
}

.trae-add-to-chat-card {
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  margin: 0 !important;
  padding: 0 !important;
  display: block;
  overflow: hidden !important;
  background: var(--trae-bg-menu) !important;
  border: 1px solid var(--trae-border-l1) !important;
  border-radius: 8px !important;
  box-shadow: var(--trae-floating-shadow) !important;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif !important;
  transition:
    width 0.25s cubic-bezier(0.4, 0, 0.2, 1),
    height 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}

.trae-add-to-chat-content {
  position: relative;
  width: max-content !important;
  min-width: 0 !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

.trae-fade-exit {
  opacity: 0;
  transition: opacity 0.15s ease-out;
}

.trae-fade-enter {
  opacity: 1;
  transition: opacity 0.2s ease-in;
}

.trae-buttons-view {
  display: flex !important;
  align-items: center;
  width: max-content !important;
  min-width: 0 !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  gap: 6px !important;
  padding: 4px !important;
  background: transparent !important;
}

.trae-add-to-chat-card button {
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  margin: 0 !important;
  box-shadow: none !important;
  font: inherit !important;
  letter-spacing: 0 !important;
  appearance: none !important;
  -webkit-appearance: none !important;
  transform: none !important;
  transition: none !important;
  animation: none !important;
}

.trae-add-to-chat-card .trae-action-button {
  display: inline-flex !important;
  align-items: center;
  height: 24px !important;
  min-height: 24px !important;
  max-height: 24px !important;
  gap: 4px !important;
  padding: 4px 8px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 4px !important;
  cursor: pointer;
  transform: none !important;
  transition: none !important;
  animation: none !important;
}

.trae-add-to-chat-card .trae-action-button:hover {
  background: var(--trae-bg-overlay-l2) !important;
}

.trae-add-to-chat-card .trae-action-button:active {
  background: var(--trae-bg-overlay-l3) !important;
}

.trae-add-to-chat-card .trae-action-button:focus-visible {
  outline: 2px solid var(--trae-status-primary);
  outline-offset: 1px;
}

.trae-action-button-icon {
  display: flex !important;
  align-items: center;
  justify-content: center;
  width: 16px !important;
  min-width: 16px !important;
  max-width: 16px !important;
  height: 16px !important;
  min-height: 16px !important;
  max-height: 16px !important;
  margin: 0 !important;
  padding: 0 !important;
  color: var(--trae-icon-default);
  flex-shrink: 0;
}

.trae-action-button-icon > svg {
  display: block !important;
  width: 16px !important;
  height: 16px !important;
  max-width: none !important;
  max-height: none !important;
}

.trae-action-button-title {
  margin: 0 !important;
  padding: 0 !important;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  font-size: 11px;
  font-weight: 500;
  line-height: 16px;
  color: var(--trae-text-default);
  white-space: nowrap;
}

.trae-edit-toolbar-button-active {
  background: var(--bg-bg-brand-disabled, rgba(75, 63, 227, 0.22)) !important;
  color: var(--icon-icon-brand, #4b3fe3) !important;
  font-weight: bold !important;
}

.trae-edit-toolbar-button-active:hover {
  background: var(--bg-bg-brand-popup, rgba(170, 183, 255, 0.36)) !important;
}

.trae-edit-toolbar button[data-action='alignment-dropdown']:hover,
.trae-edit-toolbar button[data-action='text-align-dropdown']:hover,
.trae-edit-toolbar button[data-action='font-decrease']:hover,
.trae-edit-toolbar button[data-action='font-increase']:hover,
.trae-edit-toolbar button[data-action^='align-']:hover {
  border-radius: 8px;
  background: var(--bg-bg-overlay-l1, rgba(115, 115, 115, 0.08)) !important;
}

.trae-edit-toolbar button[data-action='alignment-dropdown']:active,
.trae-edit-toolbar button[data-action='text-align-dropdown']:active,
.trae-edit-toolbar button[data-action='font-decrease']:active,
.trae-edit-toolbar button[data-action='font-increase']:active,
.trae-edit-toolbar button[data-action^='align-']:active {
  border-radius: 8px;
  background: var(--bg-bg-overlay-l2, rgba(115, 115, 115, 0.12)) !important;
}

.trae-comment-input {
  background: transparent;
  color: var(--trae-text-default);
  caret-color: var(--trae-text-default);
}

.trae-comment-input::placeholder {
  color: var(--trae-text-tertiary);
}

.trae-edit-panel,
.trae-edit-panel *,
.trae-edit-panel *::before,
.trae-edit-panel *::after {
  box-sizing: border-box !important;
}

.trae-edit-panel {
  min-width: 0 !important;
  max-width: none !important;
  min-height: 0 !important;
  max-height: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: var(--trae-bg-menu) !important;
  border: 1px solid var(--trae-border-l1) !important;
  border-radius: 12px !important;
  box-shadow: var(--trae-panel-shadow) !important;
}

.trae-point-edit-bar {
  width: max-content !important;
  min-width: 0 !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 8px !important;
  gap: 6px !important;
  background: var(--trae-bg-menu) !important;
}

.trae-point-edit-actions {
  width: max-content !important;
  min-width: 0 !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

.trae-edit-panel button {
  margin: 0 !important;
  box-shadow: none !important;
  transform: none !important;
  transition: none !important;
  animation: none !important;
  appearance: none !important;
  -webkit-appearance: none !important;
}

.trae-point-edit-bar button {
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  height: 28px !important;
  min-height: 28px !important;
  max-height: 28px !important;
  margin: 0 !important;
  box-shadow: none !important;
  font: inherit !important;
  letter-spacing: 0 !important;
  appearance: none !important;
  -webkit-appearance: none !important;
  transform: none !important;
  transition: none !important;
  animation: none !important;
}

.trae-point-edit-bar button:not(.trae-edit-toolbar-button-active) {
  background: transparent !important;
  color: var(--trae-icon-default) !important;
}

.trae-point-edit-bar button:not(.trae-edit-toolbar-button-active):hover {
  background: var(--trae-bg-overlay-l1) !important;
}

.trae-point-edit-bar button[data-action='font-decrease'],
.trae-point-edit-bar button[data-action='font-increase'],
.trae-point-edit-bar button[data-action='bold'],
.trae-point-edit-bar .trae-btn-replace-image,
.trae-point-edit-bar .trae-btn-regenerate-image,
.trae-point-edit-bar .trae-btn-delete-element {
  width: 28px !important;
  min-width: 28px !important;
  max-width: 28px !important;
  padding: 0 !important;
}

.trae-point-edit-bar button[data-action='alignment-dropdown'],
.trae-point-edit-bar button[data-action='text-align-dropdown'] {
  padding: 0 6px 0 8px !important;
}

.trae-point-edit-bar .trae-btn-ai-edit {
  padding: 0 6px !important;
}

.trae-font-size-display {
  width: 32px !important;
  min-width: 32px !important;
  max-width: 32px !important;
  height: 28px !important;
  min-height: 28px !important;
  max-height: 28px !important;
  margin: 0 !important;
  padding: 0 !important;
}

.trae-edit-panel svg[width='16'] {
  width: 16px !important;
  height: 16px !important;
  max-width: none !important;
  max-height: none !important;
}

.trae-edit-panel svg[width='12'] {
  width: 12px !important;
  height: 12px !important;
  max-width: none !important;
  max-height: none !important;
}

.trae-point-edit-bar,
.trae-point-comment-input-bar,
.trae-comment-only-panel {
  transform-origin: top center;
  will-change: opacity, transform;
}

.trae-edit-panel:not(.trae-edit-panel-leave) {
  pointer-events: auto !important;
}

.trae-edit-bar-enter {
  animation: trae-edit-bar-enter var(--transition-normal, 0.18s cubic-bezier(0.2, 0, 0, 1)) both;
}

.trae-edit-bar-leave {
  pointer-events: none;
  animation: trae-edit-bar-leave var(--transition-fast, 0.14s ease) both;
}

.trae-edit-panel-leave {
  pointer-events: none;
  animation: trae-edit-panel-leave var(--transition-fast, 0.14s ease) both;
}

.trae-edit-panel [data-trae-tooltip] {
  position: relative;
}

.trae-edit-panel [data-trae-tooltip]::after {
  content: attr(data-trae-tooltip);
  position: absolute;
  left: 50%;
  bottom: calc(100% + 8px);
  z-index: var(--trae-layer-edit-tooltip);
  padding: 6px 10px;
  border-radius: 6px;
  background: var(--trae-bg-invert, var(--bg-bg-invert));
  color: var(--trae-text-onaccent, var(--text-text-onaccent));
  box-shadow: var(--trae-floating-shadow);
  font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Text', 'PingFang SC', sans-serif;
  font-size: 11px;
  font-weight: 500;
  line-height: 16px;
  letter-spacing: 0.039px;
  white-space: nowrap;
  pointer-events: none;
  box-sizing: border-box;
  opacity: 0;
  transform: translateX(-50%);
  visibility: hidden;
}

.trae-edit-panel [data-trae-tooltip]::before {
  content: '';
  position: absolute;
  left: 50%;
  bottom: calc(100% + 5px);
  z-index: var(--trae-layer-edit-tooltip);
  width: 8px;
  height: 4px;
  background: var(--trae-bg-invert, var(--bg-bg-invert));
  clip-path: polygon(0 0, 100% 0, 50% 100%);
  transform: translateX(-50%);
  pointer-events: none;
  opacity: 0;
  visibility: hidden;
}

.trae-edit-panel [data-trae-tooltip]:hover::after,
.trae-edit-panel [data-trae-tooltip]:focus-visible::after,
.trae-edit-panel [data-trae-tooltip]:hover::before,
.trae-edit-panel [data-trae-tooltip]:focus-visible::before {
  opacity: 1;
  visibility: visible;
}

.trae-edit-panel .trae-comment-btn {
  justify-content: center;
  cursor: pointer;
  font-family: 'SF Pro Text', 'PingFang SC', -apple-system, BlinkMacSystemFont, sans-serif !important;
  font-size: 14px !important;
  font-weight: 400 !important;
  line-height: 20px !important;
  letter-spacing: -0.02em !important;
  transition: none !important;
}

.trae-comment-btn:disabled {
  cursor: not-allowed;
}

.trae-comment-btn:focus-visible {
  outline: 2px solid var(--trae-status-primary);
  outline-offset: 1px;
}

.trae-comment-btn-primary {
  background: var(--trae-bg-invert);
  color: var(--trae-text-onaccent);
}

.trae-comment-btn-primary:hover:not(:disabled) {
  background: var(--trae-bg-invert-hover);
}

.trae-comment-btn-primary:active:not(:disabled) {
  background: var(--trae-bg-invert-active);
}

.trae-comment-btn-primary:disabled {
  background: var(--trae-bg-invert-disabled);
  color: var(--trae-text-disabled);
}

.trae-comment-btn-secondary {
  background: var(--trae-bg-overlay-l2);
  color: var(--trae-text-default);
}

.trae-comment-btn-secondary:hover:not(:disabled) {
  background: var(--trae-bg-overlay-l3);
}

.trae-comment-btn-secondary:active:not(:disabled) {
  background: var(--trae-bg-overlay-l4);
}

.trae-comment-btn-secondary:disabled {
  background: var(--trae-bg-overlay-l2);
  color: var(--trae-text-disabled);
}

.trae-comment-btn-text {
  background: transparent;
  color: var(--trae-text-default);
}

.trae-comment-btn-text:hover:not(:disabled) {
  border-radius: 8px;
  background: var(--bg-bg-overlay-l1, var(--trae-bg-overlay-l1));
  color: var(--trae-text-default-hover);
}

.trae-comment-btn-text:active:not(:disabled) {
  border-radius: 8px;
  background: var(--trae-bg-overlay-l2);
  color: var(--trae-text-default-active);
}

.trae-comment-btn-text:disabled {
  background: transparent;
  color: var(--trae-text-disabled);
}

.trae-marking-btn {
  justify-content: center;
}

.trae-marking-btn:hover:not(:disabled) {
  background: var(--trae-bg-overlay-l1) !important;
}

.trae-marking-btn-active {
  background: var(--bg-bg-brand-disabled, rgba(75, 63, 227, 0.22)) !important;
  color: var(--icon-icon-brand, var(--trae-icon-brand)) !important;
}

.trae-marking-btn-active:hover {
  background: var(--bg-bg-brand-popup, rgba(170, 183, 255, 0.36)) !important;
  color: var(--icon-icon-brand, var(--trae-icon-brand)) !important;
}

.trae-marking-btn:active:not(:disabled) {
  background: var(--trae-bg-overlay-l2) !important;
}

.trae-marking-btn:disabled {
  color: var(--trae-text-disabled) !important;
  cursor: not-allowed !important;
}

.trae-action-button-shortcut {
  display: flex;
  align-items: center;
  gap: 2px;
  color: var(--trae-icon-secondary);
  flex-shrink: 0;
}

.trae-shortcut-container {
  display: flex;
  align-items: center;
  gap: 2px;
}

.trae-shortcut-container > svg {
  display: block !important;
  width: 12px !important;
  height: 12px !important;
  max-width: none !important;
  max-height: none !important;
}

.trae-shortcut-key {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  font-size: 11px;
  font-weight: 500;
  line-height: 12px;
  color: var(--trae-icon-secondary);
}

.trae-add-to-chat-divider {
  width: 2px;
  height: 12px;
  padding: 0 6px;
  box-sizing: content-box;
  background-clip: content-box;
  background-color: var(--trae-border-l2);
  flex-shrink: 0;
}

.trae-editor-view {
  display: flex;
  flex-direction: column;
  width: 320px;
  padding: 8px;
  background: transparent;
}

.trae-editor-text-container {
  display: flex;
  align-items: center;
  padding: 8px;
  background: var(--trae-bg-overlay-l1);
  border: 1px solid var(--trae-border-l3);
  border-radius: 4px;
  gap: 8px;
}

.trae-editor-textarea {
  flex: 1;
  padding: 0 2px;
  border: none;
  background: transparent;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  font-size: 13px;
  font-weight: 400;
  line-height: 20px;
  color: var(--trae-text-default);
  resize: none;
  outline: none;
  overflow-y: auto;
  max-height: 140px;
}

.trae-editor-textarea::placeholder {
  color: var(--trae-text-tertiary);
}

.trae-editor-action-bar {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 4px;
  max-height: 0;
  opacity: 0;
  overflow: hidden;
  transition:
    max-height 0.2s ease-out,
    opacity 0.2s ease-out,
    margin-top 0.2s ease-out;
}

.trae-editor-action-bar-visible {
  max-height: 32px !important;
  opacity: 1 !important;
  margin-top: 8px !important;
}

.trae-add-to-chat-card .trae-editor-cancel-button {
  display: flex !important;
  align-items: center;
  justify-content: center;
  width: auto !important;
  height: 24px !important;
  min-height: 24px !important;
  max-height: 24px !important;
  padding: 0 4px !important;
  background: var(--trae-bg-overlay-l2) !important;
  border: none !important;
  border-radius: 4px !important;
  box-shadow: none !important;
  cursor: pointer;
  transform: none !important;
  transition: none !important;
  animation: none !important;
}

.trae-add-to-chat-card .trae-editor-cancel-button:hover {
  background: var(--trae-bg-overlay-l3) !important;
}

.trae-add-to-chat-card .trae-editor-cancel-button:active {
  background: var(--trae-bg-overlay-l3) !important;
}

.trae-add-to-chat-card .trae-editor-cancel-button:focus-visible {
  outline: 2px solid var(--trae-status-primary);
  outline-offset: 1px;
}

.trae-editor-cancel-text {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  font-size: 11px;
  font-weight: 500;
  line-height: 16px;
  color: var(--trae-text-default);
  white-space: nowrap;
  padding: 0 4px;
}

.trae-add-to-chat-card .trae-editor-submit-button {
  display: flex !important;
  align-items: center;
  justify-content: center;
  width: auto !important;
  height: 24px !important;
  min-height: 24px !important;
  max-height: 24px !important;
  padding: 0 8px !important;
  background: var(--trae-bg-invert) !important;
  border: none !important;
  border-radius: 4px !important;
  box-shadow: none !important;
  cursor: pointer;
  transform: none !important;
  transition: none !important;
  animation: none !important;
}

.trae-add-to-chat-card .trae-editor-submit-button:hover {
  background: var(--trae-bg-invert-hover) !important;
}

.trae-add-to-chat-card .trae-editor-submit-button:active {
  background: var(--trae-bg-invert-active) !important;
}

.trae-add-to-chat-card .trae-editor-submit-button:focus-visible {
  outline: 2px solid var(--trae-status-primary);
  outline-offset: 1px;
}

.trae-editor-submit-text {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  font-size: 11px;
  font-weight: 500;
  line-height: 16px;
  color: var(--trae-text-onaccent);
  white-space: nowrap;
  padding: 0 4px;
}

.trae-editor-submit-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 12px;
  height: 12px;
  color: var(--trae-icon-onaccent);
  flex-shrink: 0;
}

.trae-success-view {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 0 12px;
  height: 32px;
  white-space: nowrap;
}

.trae-success-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 16px;
  height: 16px;
  color: var(--trae-status-success);
  flex-shrink: 0;
}

.trae-success-text {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  font-size: 12px;
  font-weight: 400;
  line-height: 18px;
  color: var(--trae-text-default);
  user-select: none;
}
</style><style data-trae-pptx-captured-css="true">* { margin: 0px; padding: 0px; box-sizing: border-box; }
html, body { height: 100%; overflow: hidden; background: rgb(0, 0, 0); }
body { -webkit-tap-highlight-color: transparent; cursor: grab; touch-action: none; user-select: none; }
#scene { position: fixed; inset: 0px; overflow: hidden; perspective: 1500px; perspective-origin: 50% 55%; background: rgb(0, 0, 0); }
#world { position: absolute; inset: 0px; transform-style: preserve-3d; will-change: transform; }
#float { position: absolute; inset: 0px; transform-style: preserve-3d; animation: 18s ease-in-out 0s infinite normal none running float; }
@keyframes float { 
  0%, 100% { transform: translate3d(0px, -10px, 0px); }
  50% { transform: translate3d(0px, 12px, 0px); }
}
.layer { position: absolute; inset: -8%; transform-style: preserve-3d; pointer-events: none; }
#stars { transform: translateZ(-260px) scale(1.22); }
.star { position: absolute; border-radius: 50%; background: rgb(230, 239, 255); animation-name: twinkle; animation-timing-function: ease-in-out; animation-iteration-count: infinite; }
@keyframes twinkle { 
  0%, 100% { opacity: 0.08; }
  50% { opacity: 0.9; }
}
.stage { transform: translateZ(0px); }
#castle { display: block; width: 100%; height: 100%; }
:root { --trae-layer-image-download: 89990; --trae-layer-browser-inspect-overlay: 90000; --trae-layer-browser-inspect-highlight: 90010; --trae-layer-browser-inspect-action: 90020; --trae-layer-text-selection-action: 90030; --trae-layer-edit-tooltip: 100095; }
:root, [data-trae-theme="dark"] { --trae-bg-base-default: #171717; --trae-bg-menu: #222427; --trae-bg-overlay-l1: rgba(255, 255, 255, 0.04); --trae-bg-overlay-l2: rgba(255, 255, 255, 0.08); --trae-bg-overlay-l3: rgba(255, 255, 255, 0.12); --trae-bg-overlay-l4: rgba(255, 255, 255, 0.16); --trae-bg-invert: #f5f9fe; --trae-bg-invert-hover: #e8ecf0; --trae-bg-invert-active: #dce0e4; --trae-bg-invert-disabled: rgba(224, 226, 242, 0.12); --bg-bg-brand-disabled: rgba(75, 63, 227, 0.35); --bg-bg-brand-popup: rgba(106, 111, 255, 0.15); --trae-border-l1: #e0e2f217; --trae-border-l2: rgba(255, 255, 255, 0.12); --trae-border-l3: rgba(255, 255, 255, 0.08); --trae-border-neutral-l3: rgba(229, 229, 229, 0.20); --trae-border-brand: #6a6fff; --trae-text-default: #f5f9fe; --trae-text-default-hover: #f5f9fe; --trae-text-default-active: #f5f9fe; --trae-text-secondary: rgba(245, 249, 254, 0.5); --trae-text-tertiary: rgba(245, 249, 254, 0.4); --trae-text-disabled: #666b75; --trae-text-onaccent: #222427; --trae-icon-default: #f5f9fe; --trae-icon-secondary: rgba(245, 249, 254, 0.5); --trae-icon-brand: #6a6fff; --icon-icon-brand: var(--trae-icon-brand); --trae-icon-onaccent: #222427; --trae-status-success: #22c55e; --trae-status-primary: #3b82f6; --trae-status-primary-default: #387bff; --trae-status-primary-surface-l1: rgba(53, 121, 255, 0.18); --trae-status-success-default: #33c192; --trae-status-success-surface-l1: rgba(0, 165, 110, 0.18); --trae-status-error-default: #f65a5a; --trae-status-error-surface-l1: rgba(246, 70, 70, 0.18); --trae-annotation-marker-bg: #4b3fe3; --trae-annotation-marker-text: #ffffff; --trae-annotation-region-border: var(--trae-status-primary-default); --trae-region-outside-mask-bg: rgba(0, 0, 0, 0.32); --trae-panel-shadow: 0px 6px 24px -1px rgba(0, 0, 0, 0.16); --trae-floating-shadow: 0px 2px 8px 0px rgba(0, 0, 0, 0.2); --trae-shadow-elevation-50: 0 1px 2px -1px rgba(0, 0, 0, 0.45); --text-text-default: var(--trae-text-default); --text-text-onaccent: var(--trae-text-onaccent); --bg-bg-menu: var(--trae-bg-menu); --bg-bg-white: var(--trae-bg-menu); --bg-bg-invert: var(--trae-bg-invert); --bg-bg-invert-disabled: var(--trae-bg-invert-disabled); --bg-bg-overlay-l1: var(--trae-bg-overlay-l1); --bg-bg-overlay-l2: var(--trae-bg-overlay-l2); --bg-bg-overlay-l3: var(--trae-bg-overlay-l3); --border-border-neutral-l1: var(--trae-border-l1); --border-border-brand: var(--trae-border-brand); --border-border-brand-half: rgba(106, 111, 255, 0.4); --status-error-default: var(--trae-status-error-default); --status-error-surface-l1: var(--trae-status-error-surface-l1); --radius-radius-md-12: 12px; --spacers-spacer-0: 0; --spacers-spacer-6: 6px; }
[data-trae-theme="light"] { --trae-bg-base-default: #fafafa; --trae-bg-menu: #ffffff; --trae-bg-overlay-l1: rgba(0, 0, 0, 0.04); --trae-bg-overlay-l2: rgba(0, 0, 0, 0.06); --trae-bg-overlay-l3: rgba(0, 0, 0, 0.08); --trae-bg-overlay-l4: rgba(0, 0, 0, 0.12); --trae-bg-invert: #1f2328; --trae-bg-invert-hover: #32383f; --trae-bg-invert-active: #444d56; --trae-bg-invert-disabled: rgba(115, 115, 115, 0.20); --bg-bg-brand-disabled: rgba(75, 63, 227, 0.22); --bg-bg-brand-popup: rgba(170, 183, 255, 0.36); --trae-border-l1: rgba(0, 0, 0, 0.1); --trae-border-l2: rgba(0, 0, 0, 0.12); --trae-border-l3: rgba(0, 0, 0, 0.08); --trae-border-neutral-l3: rgba(115, 115, 115, 0.36); --trae-border-brand: #4b3fe3; --trae-text-default: #1f2328; --trae-text-default-hover: #111214; --trae-text-default-active: #111214; --trae-text-secondary: rgba(31, 35, 40, 0.5); --trae-text-tertiary: rgba(31, 35, 40, 0.4); --trae-text-disabled: #a1a1a1; --trae-text-onaccent: #ffffff; --trae-icon-default: #1f2328; --trae-icon-secondary: rgba(31, 35, 40, 0.5); --trae-icon-brand: #4b3fe3; --icon-icon-brand: var(--trae-icon-brand); --trae-icon-onaccent: #ffffff; --trae-status-success: #22c55e; --trae-status-primary: #3b82f6; --trae-status-primary-default: #2f74ff; --trae-status-primary-surface-l1: rgba(47, 116, 255, 0.12); --trae-status-success-default: #15a877; --trae-status-success-surface-l1: rgba(64, 176, 139, 0.12); --trae-status-error-default: #e8463a; --trae-status-error-surface-l1: rgba(232, 70, 58, 0.12); --trae-annotation-marker-bg: #4b3fe3; --trae-annotation-marker-text: #ffffff; --trae-annotation-region-border: var(--trae-status-primary-default); --trae-region-outside-mask-bg: rgba(0, 0, 0, 0.18); --trae-panel-shadow: 0px 6px 24px -1px rgba(24, 24, 24, 0.06); --trae-floating-shadow: 0px 2px 8px 0px rgba(24, 24, 24, 0.2); --trae-shadow-elevation-50: 0 1px 2px -1px rgba(24, 24, 24, 0.08); --text-text-default: var(--trae-text-default); --text-text-onaccent: var(--trae-text-onaccent); --bg-bg-menu: var(--trae-bg-menu); --bg-bg-white: var(--trae-bg-menu); --bg-bg-invert: var(--trae-bg-invert); --bg-bg-invert-disabled: var(--trae-bg-invert-disabled); --bg-bg-overlay-l1: var(--trae-bg-overlay-l1); --bg-bg-overlay-l2: var(--trae-bg-overlay-l2); --bg-bg-overlay-l3: var(--trae-bg-overlay-l3); --border-border-neutral-l1: var(--trae-border-l1); --border-border-brand: var(--trae-border-brand); --border-border-brand-half: rgba(75, 63, 227, 0.4); --status-error-default: var(--trae-status-error-default); --status-error-surface-l1: var(--trae-status-error-surface-l1); --radius-radius-md-12: 12px; --spacers-spacer-0: 0; --spacers-spacer-6: 6px; }
@keyframes trae-spin { 
  100% { transform: rotate(360deg); }
}
@keyframes trae-edit-bar-enter { 
  0% { opacity: 0; transform: translateY(-4px) scale(0.98); }
  100% { opacity: 1; transform: translateY(0px) scale(1); }
}
@keyframes trae-edit-bar-leave { 
  0% { opacity: 1; transform: translateY(0px) scale(1); }
  100% { opacity: 0; transform: translateY(-4px) scale(0.98); }
}
@keyframes trae-edit-panel-leave { 
  0% { opacity: 1; transform: translateY(0px) scale(1); }
  100% { opacity: 0; transform: translateY(-4px) scale(0.98); }
}
.trae-edit-mode-active:not(.trae-edit-mode-dragging) body :not([data-trae-edit-ui]):not([data-trae-edit-ui] *) { transition: none !important; animation-play-state: paused !important; }
.trae-edit-mode-reorder-hit-test [data-trae-edit-ui]:not(.trae-edit-pointer-shield):not(.trae-edit-panel), .trae-edit-mode-reorder-hit-test [data-trae-edit-ui]:not(.trae-edit-pointer-shield):not(.trae-edit-panel) * { pointer-events: none !important; }
.trae-browser-inspect-overlay { position: fixed; top: 0px; left: 0px; width: 100%; height: 100%; z-index: var(--trae-layer-browser-inspect-overlay); pointer-events: auto; background: transparent; }
.trae-browser-inspect-highlight-box { position: absolute; top: 0px; left: 0px; z-index: var(--trae-layer-browser-inspect-highlight); display: none; }
.trae-browser-inspect-highlight-tag { position: absolute; left: 0px; top: 0px; height: 18px; padding: 0px 6px; box-sizing: border-box; border-radius: 4px; background-color: var(--trae-status-success-default); color: var(--trae-text-onaccent); font-size: 12px; font-weight: 400; display: none; align-items: center; z-index: var(--trae-layer-browser-inspect-action); }
.trae-browser-inspect-highlight-box-show { display: flex; }
.trae-browser-inspect-highlight-tag.trae-browser-inspect-highlight-box-show { display: none; }
.trae-browser-inspect-select-button.trae-browser-inspect-highlight-box-show { display: block !important; }
.trae-browser-inspect-select-button { position: absolute; top: 0px; left: 0px; display: none; z-index: var(--trae-layer-browser-inspect-action); }
.trae-browser-inspect-select-highlight-box { background: transparent !important; }
.trae-browser-inspect-select-highlight-box .trae-browser-inspect-highlight-tag { background-color: var(--trae-status-success-default); }
.trae-add-to-chat-card, .trae-add-to-chat-card *, .trae-add-to-chat-card ::before, .trae-add-to-chat-card ::after { box-sizing: border-box !important; }
.trae-add-to-chat-card { display: block; transition: width 0.25s cubic-bezier(0.4, 0, 0.2, 1), height 0.25s cubic-bezier(0.4, 0, 0.2, 1); width: auto !important; min-width: 0px !important; max-width: none !important; height: auto !important; min-height: 0px !important; max-height: none !important; margin: 0px !important; padding: 0px !important; overflow: hidden !important; background: var(--trae-bg-menu) !important; border: 1px solid var(--trae-border-l1) !important; border-radius: 8px !important; box-shadow: var(--trae-floating-shadow) !important; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif !important; }
.trae-add-to-chat-content { position: relative; width: max-content !important; min-width: 0px !important; height: auto !important; min-height: 0px !important; margin: 0px !important; padding: 0px !important; }
.trae-fade-exit { opacity: 0; transition: opacity 0.15s ease-out; }
.trae-fade-enter { opacity: 1; transition: opacity 0.2s ease-in; }
.trae-buttons-view { align-items: center; display: flex !important; width: max-content !important; min-width: 0px !important; height: auto !important; min-height: 0px !important; margin: 0px !important; gap: 6px !important; padding: 4px !important; background: transparent !important; }
.trae-add-to-chat-card button { width: auto !important; min-width: 0px !important; max-width: none !important; height: auto !important; min-height: 0px !important; max-height: none !important; margin: 0px !important; box-shadow: none !important; font: inherit !important; letter-spacing: 0px !important; appearance: none !important; transform: none !important; transition: none !important; animation: auto ease 0s 1 normal none running none !important; }
.trae-add-to-chat-card .trae-action-button { align-items: center; cursor: pointer; display: inline-flex !important; height: 24px !important; min-height: 24px !important; max-height: 24px !important; gap: 4px !important; padding: 4px 8px !important; background: transparent !important; border: none !important; border-radius: 4px !important; transform: none !important; transition: none !important; animation: auto ease 0s 1 normal none running none !important; }
.trae-add-to-chat-card .trae-action-button:hover { background: var(--trae-bg-overlay-l2) !important; }
.trae-add-to-chat-card .trae-action-button:active { background: var(--trae-bg-overlay-l3) !important; }
.trae-add-to-chat-card .trae-action-button:focus-visible { outline: 2px solid var(--trae-status-primary); outline-offset: 1px; }
.trae-action-button-icon { align-items: center; justify-content: center; color: var(--trae-icon-default); flex-shrink: 0; display: flex !important; width: 16px !important; min-width: 16px !important; max-width: 16px !important; height: 16px !important; min-height: 16px !important; max-height: 16px !important; margin: 0px !important; padding: 0px !important; }
.trae-action-button-icon > svg { display: block !important; width: 16px !important; height: 16px !important; max-width: none !important; max-height: none !important; }
.trae-action-button-title { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; font-size: 11px; font-weight: 500; line-height: 16px; color: var(--trae-text-default); white-space: nowrap; margin: 0px !important; padding: 0px !important; }
.trae-edit-toolbar-button-active { background: var(--bg-bg-brand-disabled, rgba(75, 63, 227, 0.22)) !important; color: var(--icon-icon-brand, #4b3fe3) !important; font-weight: bold !important; }
.trae-edit-toolbar-button-active:hover { background: var(--bg-bg-brand-popup, rgba(170, 183, 255, 0.36)) !important; }
.trae-edit-toolbar button[data-action="alignment-dropdown"]:hover, .trae-edit-toolbar button[data-action="text-align-dropdown"]:hover, .trae-edit-toolbar button[data-action="font-decrease"]:hover, .trae-edit-toolbar button[data-action="font-increase"]:hover, .trae-edit-toolbar button[data-action^="align-"]:hover { border-radius: 8px; background: var(--bg-bg-overlay-l1, rgba(115, 115, 115, 0.08)) !important; }
.trae-edit-toolbar button[data-action="alignment-dropdown"]:active, .trae-edit-toolbar button[data-action="text-align-dropdown"]:active, .trae-edit-toolbar button[data-action="font-decrease"]:active, .trae-edit-toolbar button[data-action="font-increase"]:active, .trae-edit-toolbar button[data-action^="align-"]:active { border-radius: 8px; background: var(--bg-bg-overlay-l2, rgba(115, 115, 115, 0.12)) !important; }
.trae-comment-input { background: transparent; color: var(--trae-text-default); caret-color: var(--trae-text-default); }
.trae-comment-input::placeholder { color: var(--trae-text-tertiary); }
.trae-edit-panel, .trae-edit-panel *, .trae-edit-panel ::before, .trae-edit-panel ::after { box-sizing: border-box !important; }
.trae-edit-panel { min-width: 0px !important; max-width: none !important; min-height: 0px !important; max-height: none !important; margin: 0px !important; padding: 0px !important; background: var(--trae-bg-menu) !important; border: 1px solid var(--trae-border-l1) !important; border-radius: 12px !important; box-shadow: var(--trae-panel-shadow) !important; }
.trae-point-edit-bar { width: max-content !important; min-width: 0px !important; height: auto !important; min-height: 0px !important; margin: 0px !important; padding: 8px !important; gap: 6px !important; background: var(--trae-bg-menu) !important; }
.trae-point-edit-actions { width: max-content !important; min-width: 0px !important; min-height: 0px !important; margin: 0px !important; padding: 0px !important; }
.trae-edit-panel button { margin: 0px !important; box-shadow: none !important; transform: none !important; transition: none !important; animation: auto ease 0s 1 normal none running none !important; appearance: none !important; }
.trae-point-edit-bar button { width: auto !important; min-width: 0px !important; max-width: none !important; height: 28px !important; min-height: 28px !important; max-height: 28px !important; margin: 0px !important; box-shadow: none !important; font: inherit !important; letter-spacing: 0px !important; appearance: none !important; transform: none !important; transition: none !important; animation: auto ease 0s 1 normal none running none !important; }
.trae-point-edit-bar button:not(.trae-edit-toolbar-button-active) { background: transparent !important; color: var(--trae-icon-default) !important; }
.trae-point-edit-bar button:not(.trae-edit-toolbar-button-active):hover { background: var(--trae-bg-overlay-l1) !important; }
.trae-point-edit-bar button[data-action="font-decrease"], .trae-point-edit-bar button[data-action="font-increase"], .trae-point-edit-bar button[data-action="bold"], .trae-point-edit-bar .trae-btn-replace-image, .trae-point-edit-bar .trae-btn-regenerate-image, .trae-point-edit-bar .trae-btn-delete-element { width: 28px !important; min-width: 28px !important; max-width: 28px !important; padding: 0px !important; }
.trae-point-edit-bar button[data-action="alignment-dropdown"], .trae-point-edit-bar button[data-action="text-align-dropdown"] { padding: 0px 6px 0px 8px !important; }
.trae-point-edit-bar .trae-btn-ai-edit { padding: 0px 6px !important; }
.trae-font-size-display { width: 32px !important; min-width: 32px !important; max-width: 32px !important; height: 28px !important; min-height: 28px !important; max-height: 28px !important; margin: 0px !important; padding: 0px !important; }
.trae-edit-panel svg[width="16"] { width: 16px !important; height: 16px !important; max-width: none !important; max-height: none !important; }
.trae-edit-panel svg[width="12"] { width: 12px !important; height: 12px !important; max-width: none !important; max-height: none !important; }
.trae-point-edit-bar, .trae-point-comment-input-bar, .trae-comment-only-panel { transform-origin: center top; will-change: opacity, transform; }
.trae-edit-panel:not(.trae-edit-panel-leave) { pointer-events: auto !important; }
.trae-edit-bar-enter { animation: trae-edit-bar-enter var(--transition-normal, 0.18s cubic-bezier(0.2, 0, 0, 1)) both; }
.trae-edit-bar-leave { pointer-events: none; animation: trae-edit-bar-leave var(--transition-fast, 0.14s ease) both; }
.trae-edit-panel-leave { pointer-events: none; animation: trae-edit-panel-leave var(--transition-fast, 0.14s ease) both; }
.trae-edit-panel [data-trae-tooltip] { position: relative; }
.trae-edit-panel [data-trae-tooltip]::after { content: attr(data-trae-tooltip); position: absolute; left: 50%; bottom: calc(100% + 8px); z-index: var(--trae-layer-edit-tooltip); padding: 6px 10px; border-radius: 6px; background: var(--trae-bg-invert, var(--bg-bg-invert)); color: var(--trae-text-onaccent, var(--text-text-onaccent)); box-shadow: var(--trae-floating-shadow); font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "PingFang SC", sans-serif; font-size: 11px; font-weight: 500; line-height: 16px; letter-spacing: 0.039px; white-space: nowrap; pointer-events: none; box-sizing: border-box; opacity: 0; transform: translateX(-50%); visibility: hidden; }
.trae-edit-panel [data-trae-tooltip]::before { content: ""; position: absolute; left: 50%; bottom: calc(100% + 5px); z-index: var(--trae-layer-edit-tooltip); width: 8px; height: 4px; background: var(--trae-bg-invert, var(--bg-bg-invert)); clip-path: polygon(0px 0px, 100% 0px, 50% 100%); transform: translateX(-50%); pointer-events: none; opacity: 0; visibility: hidden; }
.trae-edit-panel [data-trae-tooltip]:hover::after, .trae-edit-panel [data-trae-tooltip]:focus-visible::after, .trae-edit-panel [data-trae-tooltip]:hover::before, .trae-edit-panel [data-trae-tooltip]:focus-visible::before { opacity: 1; visibility: visible; }
.trae-edit-panel .trae-comment-btn { justify-content: center; cursor: pointer; font-family: "SF Pro Text", "PingFang SC", -apple-system, BlinkMacSystemFont, sans-serif !important; font-size: 14px !important; font-weight: 400 !important; line-height: 20px !important; letter-spacing: -0.02em !important; transition: none !important; }
.trae-comment-btn:disabled { cursor: not-allowed; }
.trae-comment-btn:focus-visible { outline: 2px solid var(--trae-status-primary); outline-offset: 1px; }
.trae-comment-btn-primary { background: var(--trae-bg-invert); color: var(--trae-text-onaccent); }
.trae-comment-btn-primary:hover:not(:disabled) { background: var(--trae-bg-invert-hover); }
.trae-comment-btn-primary:active:not(:disabled) { background: var(--trae-bg-invert-active); }
.trae-comment-btn-primary:disabled { background: var(--trae-bg-invert-disabled); color: var(--trae-text-disabled); }
.trae-comment-btn-secondary { background: var(--trae-bg-overlay-l2); color: var(--trae-text-default); }
.trae-comment-btn-secondary:hover:not(:disabled) { background: var(--trae-bg-overlay-l3); }
.trae-comment-btn-secondary:active:not(:disabled) { background: var(--trae-bg-overlay-l4); }
.trae-comment-btn-secondary:disabled { background: var(--trae-bg-overlay-l2); color: var(--trae-text-disabled); }
.trae-comment-btn-text { background: transparent; color: var(--trae-text-default); }
.trae-comment-btn-text:hover:not(:disabled) { border-radius: 8px; background: var(--bg-bg-overlay-l1, var(--trae-bg-overlay-l1)); color: var(--trae-text-default-hover); }
.trae-comment-btn-text:active:not(:disabled) { border-radius: 8px; background: var(--trae-bg-overlay-l2); color: var(--trae-text-default-active); }
.trae-comment-btn-text:disabled { background: transparent; color: var(--trae-text-disabled); }
.trae-marking-btn { justify-content: center; }
.trae-marking-btn:hover:not(:disabled) { background: var(--trae-bg-overlay-l1) !important; }
.trae-marking-btn-active { background: var(--bg-bg-brand-disabled, rgba(75, 63, 227, 0.22)) !important; color: var(--icon-icon-brand, var(--trae-icon-brand)) !important; }
.trae-marking-btn-active:hover { background: var(--bg-bg-brand-popup, rgba(170, 183, 255, 0.36)) !important; color: var(--icon-icon-brand, var(--trae-icon-brand)) !important; }
.trae-marking-btn:active:not(:disabled) { background: var(--trae-bg-overlay-l2) !important; }
.trae-marking-btn:disabled { color: var(--trae-text-disabled) !important; cursor: not-allowed !important; }
.trae-action-button-shortcut { display: flex; align-items: center; gap: 2px; color: var(--trae-icon-secondary); flex-shrink: 0; }
.trae-shortcut-container { display: flex; align-items: center; gap: 2px; }
.trae-shortcut-container > svg { display: block !important; width: 12px !important; height: 12px !important; max-width: none !important; max-height: none !important; }
.trae-shortcut-key { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; font-size: 11px; font-weight: 500; line-height: 12px; color: var(--trae-icon-secondary); }
.trae-add-to-chat-divider { width: 2px; height: 12px; padding: 0px 6px; box-sizing: content-box; background-clip: content-box; background-color: var(--trae-border-l2); flex-shrink: 0; }
.trae-editor-view { display: flex; flex-direction: column; width: 320px; padding: 8px; background: transparent; }
.trae-editor-text-container { display: flex; align-items: center; padding: 8px; background: var(--trae-bg-overlay-l1); border: 1px solid var(--trae-border-l3); border-radius: 4px; gap: 8px; }
.trae-editor-textarea { flex: 1 1 0%; padding: 0px 2px; border: none; background: transparent; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; font-size: 13px; font-weight: 400; line-height: 20px; color: var(--trae-text-default); resize: none; outline: none; overflow-y: auto; max-height: 140px; }
.trae-editor-textarea::placeholder { color: var(--trae-text-tertiary); }
.trae-editor-action-bar { display: flex; align-items: center; justify-content: flex-end; gap: 4px; max-height: 0px; opacity: 0; overflow: hidden; transition: max-height 0.2s ease-out, opacity 0.2s ease-out, margin-top 0.2s ease-out; }
.trae-editor-action-bar-visible { max-height: 32px !important; opacity: 1 !important; margin-top: 8px !important; }
.trae-add-to-chat-card .trae-editor-cancel-button { align-items: center; justify-content: center; cursor: pointer; display: flex !important; width: auto !important; height: 24px !important; min-height: 24px !important; max-height: 24px !important; padding: 0px 4px !important; background: var(--trae-bg-overlay-l2) !important; border: none !important; border-radius: 4px !important; box-shadow: none !important; transform: none !important; transition: none !important; animation: auto ease 0s 1 normal none running none !important; }
.trae-add-to-chat-card .trae-editor-cancel-button:hover { background: var(--trae-bg-overlay-l3) !important; }
.trae-add-to-chat-card .trae-editor-cancel-button:active { background: var(--trae-bg-overlay-l3) !important; }
.trae-add-to-chat-card .trae-editor-cancel-button:focus-visible { outline: 2px solid var(--trae-status-primary); outline-offset: 1px; }
.trae-editor-cancel-text { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; font-size: 11px; font-weight: 500; line-height: 16px; color: var(--trae-text-default); white-space: nowrap; padding: 0px 4px; }
.trae-add-to-chat-card .trae-editor-submit-button { align-items: center; justify-content: center; cursor: pointer; display: flex !important; width: auto !important; height: 24px !important; min-height: 24px !important; max-height: 24px !important; padding: 0px 8px !important; background: var(--trae-bg-invert) !important; border: none !important; border-radius: 4px !important; box-shadow: none !important; transform: none !important; transition: none !important; animation: auto ease 0s 1 normal none running none !important; }
.trae-add-to-chat-card .trae-editor-submit-button:hover { background: var(--trae-bg-invert-hover) !important; }
.trae-add-to-chat-card .trae-editor-submit-button:active { background: var(--trae-bg-invert-active) !important; }
.trae-add-to-chat-card .trae-editor-submit-button:focus-visible { outline: 2px solid var(--trae-status-primary); outline-offset: 1px; }
.trae-editor-submit-text { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; font-size: 11px; font-weight: 500; line-height: 16px; color: var(--trae-text-onaccent); white-space: nowrap; padding: 0px 4px; }
.trae-editor-submit-icon { display: flex; align-items: center; justify-content: center; width: 12px; height: 12px; color: var(--trae-icon-onaccent); flex-shrink: 0; }
.trae-success-view { display: flex; align-items: center; justify-content: center; gap: 6px; padding: 0px 12px; height: 32px; white-space: nowrap; }
.trae-success-icon { display: flex; align-items: center; justify-content: center; width: 16px; height: 16px; color: var(--trae-status-success); flex-shrink: 0; }
.trae-success-text { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; font-size: 12px; font-weight: 400; line-height: 18px; color: var(--trae-text-default); user-select: none; }</style></head>
<body style="cursor: grab;">
<div id="scene">
  <div id="world">
    <div id="float">
      <div class="layer stage"><canvas id="castle" width="694" height="963"></canvas></div>
    </div>
  </div>
</div>

<script>
(() => {
  'use strict';

  const canvas = document.getElementById('castle');
  const ctx = canvas.getContext('2d');
  const world = document.getElementById('world');
  const mod = (v, m) => ((v % m) + m) % m;
  const R = (a, b) => a + Math.random() * (b - a);
  const TAU = Math.PI * 2;

  /* ---------------- 发光粒子精灵 ---------------- */
  const COLORS = ['#ffffff', '#dceaff', '#9fc4ff', '#b596ff', '#ff9dd8', '#ffe2ad', '#a8f4ff'];
  const hexA = (hex, a) => {
    const n = parseInt(hex.slice(1), 16);
    return 'rgba(' + ((n >> 16) & 255) + ',' + ((n >> 8) & 255) + ',' + (n & 255) + ',' + a + ')';
  };
  const SPRITE = 48;
  const sprites = COLORS.map((col) => {
    const cv = document.createElement('canvas');
    cv.width = cv.height = SPRITE;
    const g = cv.getContext('2d');
    const gr = g.createRadialGradient(SPRITE / 2, SPRITE / 2, 0, SPRITE / 2, SPRITE / 2, SPRITE / 2);
    gr.addColorStop(0,    hexA(col, 1));
    gr.addColorStop(0.08, hexA(col, 0.95));
    gr.addColorStop(0.20, hexA(col, 0.34));
    gr.addColorStop(0.42, hexA(col, 0.06));
    gr.addColorStop(1,    hexA(col, 0));
    g.fillStyle = gr;
    g.fillRect(0, 0, SPRITE, SPRITE);
    return cv;
  });

  /* 颗粒精灵：轮廓更硬，放大后仍清晰 */
  function makeGrain(stops) {
    const size = 24, cv = document.createElement('canvas');
    cv.width = cv.height = size;
    const g = cv.getContext('2d');
    const c = size / 2;
    const gr = g.createRadialGradient(c, c, 0, c, c, c);
    for (let i = 0; i < stops.length; i++) gr.addColorStop(stops[i][0], stops[i][1]);
    g.fillStyle = gr;
    g.fillRect(0, 0, size, size);
    return cv;
  }
  const grainSprite = makeGrain([[0, 'rgba(255,255,255,1)'], [0.42, 'rgba(232,244,255,0.96)'], [0.68, 'rgba(190,220,255,0.3)'], [1, 'rgba(170,205,255,0)']]);
  const grainPink  = makeGrain([[0, 'rgba(255,246,252,1)'], [0.42, 'rgba(255,192,236,0.96)'], [0.68, 'rgba(255,140,216,0.3)'], [1, 'rgba(255,120,205,0)']]);
  const grainBlue  = makeGrain([[0, 'rgba(242,252,255,1)'], [0.42, 'rgba(152,226,255,0.96)'], [0.68, 'rgba(92,196,255,0.3)'], [1, 'rgba(80,185,255,0)']]);

  /* ---------------- 星星精灵（带十字光芒） ---------------- */
  function makeStar(rgb, core) {
    const size = 64, cv = document.createElement('canvas');
    cv.width = cv.height = size;
    const g = cv.getContext('2d');
    const c = size / 2;
    const gr = g.createRadialGradient(c, c, 0, c, c, c);
    gr.addColorStop(0, core);
    gr.addColorStop(0.10, 'rgba(' + rgb + ',0.88)');
    gr.addColorStop(0.32, 'rgba(' + rgb + ',0.16)');
    gr.addColorStop(1, 'rgba(' + rgb + ',0)');
    g.fillStyle = gr;
    g.fillRect(0, 0, size, size);

    const hg = g.createLinearGradient(0, c, size, c);
    hg.addColorStop(0, 'rgba(' + rgb + ',0)');
    hg.addColorStop(0.42, 'rgba(' + rgb + ',0.6)');
    hg.addColorStop(0.5, 'rgba(255,255,255,0.95)');
    hg.addColorStop(0.58, 'rgba(' + rgb + ',0.6)');
    hg.addColorStop(1, 'rgba(' + rgb + ',0)');
    g.fillStyle = hg;
    g.fillRect(0, c - 0.7, size, 1.4);

    const vg = g.createLinearGradient(c, 0, c, size);
    vg.addColorStop(0, 'rgba(' + rgb + ',0)');
    vg.addColorStop(0.42, 'rgba(' + rgb + ',0.6)');
    vg.addColorStop(0.5, 'rgba(255,255,255,0.95)');
    vg.addColorStop(0.58, 'rgba(' + rgb + ',0.6)');
    vg.addColorStop(1, 'rgba(' + rgb + ',0)');
    g.fillStyle = vg;
    g.fillRect(c - 0.7, 0, 1.4, size);
    return cv;
  }
  const starSprite = makeStar('170,205,255', 'rgba(255,255,255,1)');
  const starPink   = makeStar('255,150,220', 'rgba(255,240,250,1)');
  const starBlue   = makeStar('110,205,255', 'rgba(242,252,255,1)');

  /* 开场散落：粒子从下方升起（偏下偏移 + 少量横向抖动） */
  function scatter() {
    return {
      ox: R(-150, 150),
      oy: -R(180, 900),
      oz: R(-150, 150)
    };
  }

  /* ---------------- 城堡几何 ---------------- */
  const pts = [];
  function pt(x, y, z, c, s, b) {
    if (Math.random() < 0.1) c = Math.random() < 0.5 ? 4 : 6;
    const sc = scatter();
    pts.push({ x, y, z, c, s, b, g: Math.random() < 0.45, tw: Math.random() * TAU, sp: R(0.9, 2.8), ox: sc.ox, oy: sc.oy, oz: sc.oz });
  }

  function ring(cx0, cz0, r, y, n, c, b) {
    for (let i = 0; i < n; i++) {
      const a = (i / n) * TAU;
      pt(cx0 + Math.cos(a) * r, y + R(-2, 2), cz0 + Math.sin(a) * r, c, R(2.2, 3.8), b);
    }
  }

  /* ---- 边缘流星线 ---- */
  const edgePaths = [];
  const laserRings = [];
  const laserRibs = [];
  function edgePath(points) {
    edgePaths.push({ pts: points });
  }
  function pointAt(P, cum, u) {
    const total = cum[cum.length - 1];
    const d = u * total;
    let i = 1;
    while (i < cum.length - 1 && cum[i] < d) i++;
    const seg = cum[i] - cum[i - 1] || 1;
    const f = (d - cum[i - 1]) / seg;
    const a = P[i - 1], b = P[i];
    return [
      a[0] + (b[0] - a[0]) * f,
      a[1] + (b[1] - a[1]) * f,
      a[2] + (b[2] - a[2]) * f
    ];
  }

  const CS = 1.5; // 主体建筑整体缩放

  function buildTower(o) {
    const tx = o.tx * CS, tz = o.tz * CS, r = o.r * CS, h = o.h * CS, sh = o.sh * CS;
    const rings = Math.max(8, Math.round(h / 13));

    // 体积尘
    const n = Math.round(r * h * 0.075);
    for (let i = 0; i < n; i++) {
      const a = Math.random() * TAU;
      const rr = r * R(0.7, 1.0);
      pt(tx + Math.cos(a) * rr, Math.random() * h, tz + Math.sin(a) * rr,
         2, R(1.4, 2.8), R(0.05, 0.22));
    }

    // 窗火
    const wn = Math.round(h / 14);
    for (let i = 0; i < wn; i++) {
      const a = R(-1.25, 1.25);
      const rr = r * 0.99;
      pt(tx + Math.sin(a) * rr, R(h * 0.14, h * 0.96), tz + Math.cos(a) * rr,
         Math.random() < 0.25 ? 4 : 5, R(5, 10), R(0.85, 1));
    }

    // 尖塔（锥面）
    const ribs2 = 12;
    for (let e = 0; e < ribs2; e++) {
      const a = (e / ribs2) * TAU;
      const steps = Math.max(10, Math.round(sh / 8));
      for (let i = 0; i <= steps; i++) {
        const t = i / steps;
        const rr = r * 0.98 * (1 - t);
        pt(tx + Math.cos(a) * rr, h + sh * t, tz + Math.sin(a) * rr,
           1, 2.6, 0.55 + 0.42 * t);
      }
    }
    // 塔顶装饰环 + 雉堞
    ring(tx, tz, r * 1.16, h, 110, 1, 0.85);
    ring(tx, tz, r * 1.16, h - 12, 80, 2, 0.4);
    const bat = 14;
    for (let i = 0; i < bat; i++) {
      const a = (i / bat) * TAU;
      const bx = tx + Math.cos(a) * r * 1.2, bz = tz + Math.sin(a) * r * 1.2;
      for (let j = 0; j < 4; j++) {
        pt(bx, h + 2 + j * 4, bz, 1, 2.4, 0.75 - j * 0.12);
      }
    }

    // 塔尖辉光
    pt(tx, h + sh + 4, tz, 0, 15, 1);
    pt(tx, h + sh + 12, tz, 6, 30, 0.45);

    // 边缘流星线：左 / 右 / 前 三条轮廓一路贯通到塔尖
    const armAngles = [0, Math.PI, Math.PI * 0.5];
    for (let k = 0; k < armAngles.length; k++) {
      const a = armAngles[k];
      edgePath([
        [tx + Math.cos(a) * r, 0, tz + Math.sin(a) * r],
        [tx + Math.cos(a) * r, h, tz + Math.sin(a) * r],
        [tx, h + sh, tz]
      ]);
    }

    // 激光线框：隔层轮廓环 + 纵向肋
    for (let j = 0; j <= rings; j += 2) {
      laserRings.push({ x: tx, z: tz, r: r, y: (h * j) / rings });
    }
    const laserRibN = r > 35 ? 9 : 7;
    for (let k = 0; k < laserRibN; k++) {
      const a = (k / laserRibN) * TAU;
      const px = tx + Math.cos(a) * r, pz = tz + Math.sin(a) * r;
      laserRibs.push([[px, 0, pz], [px, h, pz], [tx, h + sh, tz]]);
    }
  }

  // 城墙
  const WALL_H = 78;
  function wall(x1, x2, z1, z2) {
    x1 *= CS; x2 *= CS; z1 *= CS; z2 *= CS;
    const WH = WALL_H * CS;
    const steps = Math.max(12, Math.round(Math.hypot(x2 - x1, z2 - z1) / 7));
    for (let s = -1; s <= 1; s += 2) {
      for (let i = 0; i <= steps; i++) {
        const t = i / steps;
        const x = x1 + (x2 - x1) * t;
        const z = z1 + (z2 - z1) * t + s * 14 * CS;
        const dim = s < 0 ? 0.5 : 1;
        pt(x, WH, z, 1, 2.6, 0.34 * dim);
        if (i % 3 === 0) pt(x, WH + R(5, 9) * CS, z, 1, 3.0, 0.62 * dim);
        if (i % 4 === 0) pt(x, WH * 0.5, z, 2, 2.1, 0.2 * dim);
      }
    }
    // 墙顶流星线
    edgePath([[x1, WH, z1 + 14 * CS], [x2, WH, z2 + 14 * CS]]);
  }

  const towers = [
    { tx:    0, tz:   0, r: 46, h: 258, sh: 168 },
    { tx:  -92, tz:  42, r: 33, h: 206, sh: 132 },
    { tx:   92, tz:  42, r: 33, h: 206, sh: 132 },
    { tx: -172, tz: -18, r: 28, h: 172, sh: 108 },
    { tx:  172, tz: -18, r: 28, h: 172, sh: 108 },
    { tx: -244, tz: -76, r: 21, h: 132, sh:  84 },
    { tx:  244, tz: -76, r: 21, h: 132, sh:  84 }
  ];
  towers.forEach(buildTower);
  wall(-244, -172, -76, -18);
  wall(-172,  -92, -18,  42);
  wall( -92,    0,  42,   0);
  wall(   0,   92,   0,  42);
  wall(  92,  172,  42, -18);
  wall( 172,  244, -18, -76);

  // 基座露台
  for (let k = 0; k < 3; k++) {
    const rr = (300 - k * 30) * CS;
    const n = 220;
    for (let i = 0; i < n; i++) {
      const a = (i / n) * TAU;
      const front = (Math.sin(a) + 1) / 2;
      pt(Math.cos(a) * rr, k * 9 * CS + R(-1.2, 1.2), Math.sin(a) * rr * 0.42,
         2, 2.4, 0.07 + 0.16 * front);
    }
  }
  // 城门拱
  for (let i = 0; i < 30; i++) {
    const a = Math.PI * (0.14 + 0.72 * (i / 29));
    pt(Math.cos(a) * 30 * CS, (22 + Math.sin(a) * 30) * CS, 46 * CS, 5, R(5, 8), 0.85);
  }

  // 露台前缘 & 城门拱的流星线
  const terraceEdge = [];
  for (let i = 0; i <= 64; i++) {
    const a = (i / 64) * Math.PI;
    terraceEdge.push([Math.cos(a) * 300 * CS, 0, Math.sin(a) * 300 * 0.42 * CS]);
  }
  edgePath(terraceEdge);

  const gateEdge = [];
  for (let i = 0; i <= 24; i++) {
    const a = Math.PI * (0.12 + 0.76 * (i / 24));
    gateEdge.push([Math.cos(a) * 30 * CS, (20 + Math.sin(a) * 30) * CS, 46 * CS]);
  }
  edgePath(gateEdge);

  /* ---------------- 边缘激光线参数 ---------------- */
  edgePaths.forEach((edge) => {
    const P = edge.pts;
    const cum = [0];
    for (let i = 1; i < P.length; i++) {
      cum.push(cum[i - 1] + Math.hypot(P[i][0] - P[i - 1][0], P[i][1] - P[i - 1][1], P[i][2] - P[i - 1][2]));
    }
    edge.cum = cum;
    edge.len = cum[cum.length - 1];
    edge.dir = Math.random() < 0.3 ? -1 : 1;
    edge.head = Math.random();
    edge.head2 = Math.random();
    edge.speed = R(0.09, 0.2) * edge.dir;
    edge.spd2 = R(0.18, 0.34) * edge.dir;
    edge.tint = Math.random() < 0.3 ? 'rgb(190,220,255)' : 'rgb(225,240,255)';
  });

  /* ---------------- 星星线粒子 ---------------- */
  const lineStars = [];
  function pushStar(x, y, z, e, u, s) {
    const rv = Math.random();
    const ct = Math.random();
    const sc = scatter();
    lineStars.push({
      x, y, z, e, u, s,
      c: Math.random() < 0.7 ? 0 : (Math.random() < 0.6 ? 1 : 2),
      b: R(0.45, 0.95),
      kind: rv < 0.52 ? 0 : (rv < 0.9 ? 1 : 2),
      tint: ct < 0.16 ? 1 : (ct < 0.32 ? 2 : 0),
      tw: Math.random() * TAU,
      sp: R(1.8, 5.5),
      ox: sc.ox, oy: sc.oy, oz: sc.oz
    });
  }

  // 轮廓环
  laserRings.forEach((rg) => {
    let a = Math.random() * 0.2;
    while (a < TAU) {
      if (Math.random() > 0.1) {
        const rr = rg.r * R(0.96, 1.04);
        pushStar(rg.x + Math.cos(a) * rr, rg.y + R(-1.4, 1.4), rg.z + Math.sin(a) * rr,
                 -1, 0, R(1.2, 2.8));
      }
      a += R(0.1, 0.24);
    }
  });

  // 纵向肋
  laserRibs.forEach((path) => {
    for (let i = 1; i < path.length; i++) {
      const A = path[i - 1], B = path[i];
      const len = Math.hypot(B[0] - A[0], B[1] - A[1], B[2] - A[2]) || 1;
      let d = R(0, 8);
      while (d < len) {
        if (Math.random() > 0.12) {
          const f = d / len;
          pushStar(A[0] + (B[0] - A[0]) * f, A[1] + (B[1] - A[1]) * f,
                   A[2] + (B[2] - A[2]) * f, -1, 0, R(1.2, 3.0));
        }
        d += R(5.5, 11);
      }
    }
  });

  // 城堡轮廓边（可带流动脉冲）
  edgePaths.forEach((ed, ei) => {
    const step = R(3, 6) / (ed.len || 1);
    let u = Math.random() * step;
    while (u < 1) {
      if (Math.random() > 0.12) {
        const q = pointAt(ed.pts, ed.cum, u);
        pushStar(q[0], q[1], q[2], ei, u, R(1.4, 3.4));
      }
      u += step * R(0.7, 1.5);
    }
  });

  /* ---------------- 弧线（彗尾流光） ---------------- */
  function bezPt(p, t) {
    const mt = 1 - t;
    const a = mt * mt * mt, b = 3 * mt * mt * t, c = 3 * mt * t * t, d = t * t * t;
    return [
      a * p[0][0] + b * p[1][0] + c * p[2][0] + d * p[3][0],
      a * p[0][1] + b * p[1][1] + c * p[2][1] + d * p[3][1],
      a * p[0][2] + b * p[1][2] + c * p[2][2] + d * p[3][2]
    ];
  }

  const arcDefs = [
    { p: [[-700,   2, 160], [-380, 558, 310], [170, 676, 250], [640, 156, 130]],
      n: 1250, w: 10, j: 3.4, speed:  0.075, phase: 0.10, dir:  1, flow: 0.013 },
    { p: [[-640, 184,  40], [-286, 490, -150], [274, 443, -100], [700, -18,  20]],
      n: 900, w: 8, j: 3.2, speed: -0.055, phase: 0.28, dir: -1, flow: -0.011 }
  ];

  const arcs = arcDefs.map((cfg) => {
    const list = [];
    for (let i = 0; i < cfg.n; i++) {
      const t = Math.random();
      const q = bezPt(cfg.p, t);
      const q2 = bezPt(cfg.p, Math.min(1, t + 0.002));
      let dx = q2[0] - q[0], dy = q2[1] - q[1];
      const L = Math.hypot(dx, dy) || 1;
      dx /= L; dy /= L;
      const off = (Math.random() + Math.random() + Math.random() - 1.5) / 1.5;
      const w = cfg.w * off * R(0.3, 1);
      const cr = Math.random();
      const sc = scatter();
      list.push({
        t: t,
        jx: -dy * w + R(-1, 1) * cfg.j,
        jy:  dx * w + R(-1, 1) * cfg.j,
        jz:  R(-1, 1) * cfg.j * 2.5,
        ox: sc.ox, oy: sc.oy, oz: sc.oz,
        c: cr < 0.5 ? 0 : (cr < 0.72 ? 1 : (cr < 0.87 ? 6 : 4)),
        s: R(1.8, 5),
        b: R(0.06, 0.22),
        g: Math.random() < 0.4,
        tw: Math.random() * TAU,
        sp: R(2, 6)
      });
    }
    const head = mod(cfg.phase, 1);
    return {
      pts: list, p: cfg.p, dir: cfg.dir, speed: cfg.speed, flow: cfg.flow,
      head: head, head2: mod(head + 0.5, 1)
    };
  });

  /* ---------------- 环绕星带 ---------------- */
  const orbitBands = [
    { n: 520, R: 520, y: 168, tilt: 0.50, spd: 0.15,  ph: 0 },
    { n: 400, R: 615, y: 262, tilt: 0.58, spd: -0.10, ph: 2.1 }
  ];
  orbitBands.forEach((band) => {
    band.items = [];
    for (let i = 0; i < band.n; i++) {
      const sc = scatter();
      band.items.push({
        a0: Math.random() * TAU,
        s: R(1.8, 3.8),
        c: Math.random() < 0.7 ? 6 : (Math.random() < 0.5 ? 1 : 3),
        g: Math.random() < 0.45,
        b: R(0.5, 1.0),
        tint: Math.random() < 0.26 ? 1 : (Math.random() < 0.4 ? 2 : 0),
        st: Math.random() < 0.12,
        tw: Math.random() * TAU,
        sp: R(2, 5),
        wob: R(4, 10),
        ph: Math.random() * TAU,
        ox: sc.ox, oy: sc.oy, oz: sc.oz
      });
    }
  });

  /* ---------------- 浮尘 ---------------- */
  const dust = [];
  for (let i = 0; i < 420; i++) {
    dust.push({
      x: R(-620, 620), y: R(-20, 520), z: R(-260, 260),
      s: R(1.6, 5), spd: R(6, 26),
      tw: Math.random() * TAU, sp: R(1, 3.5),
      c: Math.random() < 0.6 ? 1 : (Math.random() < 0.5 ? 3 : 6)
    });
  }

  /* ---------------- 3D 虚空星场（全方向，随视角整体旋转） ---------------- */
  const skyStars = [];
  for (let i = 0; i < 1600; i++) {
    const u = Math.random() * 2 - 1;
    const th = Math.acos(u);
    const ph = Math.random() * TAU;
    const rad = R(700, 2100);
    skyStars.push({
      x: rad * Math.sin(th) * Math.cos(ph),
      y: rad * Math.cos(th) * 0.85 + 120,
      z: rad * Math.sin(th) * Math.sin(ph),
      s: R(1.4, 3.4),
      b: R(0.3, 0.9),
      tw: Math.random() * TAU,
      sp: R(0.8, 3),
      c: Math.random() < 0.6 ? 0 : (Math.random() < 0.55 ? 1 : (Math.random() < 0.5 ? 6 : 4))
    });
  }

  /* ---------------- 相机 / 尺寸 ---------------- */
  let W = 1, H = 1, CX = 0, BASE = 0, S = 1;
  const FOCAL = 1500;
  let yaw = 0, pitch = 0, targetYaw = 0, targetPitch = 0;
  let introE = 0, castleE = 1, SZ = 1, startTime = 0, tl = 1;
  const orbitE = [1, 1], arcE = [1, 1];
  let zoom = 1, targetZoom = 1, panX = 0, panY = 0, targetPanX = 0, targetPanY = 0;
  let cyaw = 1, syaw = 0, cpit = 1, spit = 0;
  let _sx = 0, _sy = 0, _k = 1, _z = 0;

  function project(x, y, z) {
    const X = x * cyaw + z * syaw;
    const Z = -x * syaw + z * cyaw;
    const Y = y * cpit - Z * spit;
    const Z2 = y * spit + Z * cpit;
    _z = Z2;
    _k = FOCAL / (FOCAL - Z2);
    const sc2 = S * SZ * zoom;
    _sx = CX + panX + X * _k * sc2;
    _sy = BASE + panY - Y * _k * sc2;
  }

  function resize() {
    const dpr = Math.min(window.devicePixelRatio || 1, 3);
    const r = canvas.getBoundingClientRect();
    W = Math.max(1, Math.round(r.width));
    H = Math.max(1, Math.round(r.height));
    canvas.width = Math.round(W * dpr);
    canvas.height = Math.round(H * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    CX = W / 2;
    BASE = H * 0.72;
    S = Math.min(H / 1450, W / 1350);
  }

  /* ---------------- 绘制 ---------------- */
  function drawPts(list, time, arc, ai) {
    const zs = Math.sqrt(zoom);
    const aE = arc ? arcE[ai || 0] : 0;
    for (let i = 0; i < list.length; i++) {
      const p = list[i];
      let t = 0;
      let pe;
      if (arc) {
        t = mod(p.t + time * arc.flow, 1);
        const d = Math.abs(t - 0.5) * 0.85;
        if (aE <= d) continue;
        pe = Math.min(1, (aE - d) / 0.4);
      } else {
        // 自下而上的显现线：粒子缓缓上浮聚拢
        const revealY = castleE * 1000;
        if (p.y > revealY) continue;
        pe = Math.min(1, (revealY - p.y) / 300);
      }
      const g = 1 - pe;
      if (arc) {
        const q = bezPt(arc.p, t);
        project(q[0] + p.jx + p.ox * g, q[1] + p.jy + p.oy * g, q[2] + p.jz + p.oz * g);
      } else {
        project(p.x + p.ox * g, p.y + p.oy * g, p.z + p.oz * g);
      }
      const k = _k, x = _sx, y = _sy;
      if (x < -90 || x > W + 90 || y < -110 || y > H + 110) continue;

      let a = p.b;
      if (arc) {
        const d1 = arc.dir > 0 ? mod(arc.head - t, 1) : mod(t - arc.head, 1);
        const d2 = arc.dir > 0 ? mod(arc.head2 - t, 1) : mod(t - arc.head2, 1);
        a = p.b + Math.exp(-d1 * 3.4) * 1.2 + Math.exp(-d2 * 4.0) * 0.55;
        if (a > 1.25) a = 1.25;
        a *= Math.min(1, Math.min(t, 1 - t) * 20);
      }
      a *= 0.75 + 0.25 * Math.sin(time * p.sp + p.tw);
      a *= 0.78 + (k - 0.92) * 2.0;
      if (!arc) {
        a *= 1.15;
        // 整体流动：一条光带自下而上扫过城堡
        a *= 0.74 + 0.26 * Math.sin(time * 1.5 - p.y * 0.022);
      }
      a *= arc ? pe : (0.08 + 0.92 * pe);
      if (a <= 0.008) continue;
      if (a > 1) a = 1;

      let size = p.s * k * zs;
      let img = sprites[p.c];
      if (p.g) { size = Math.max(1.2, size * 0.8); img = grainSprite; }
      ctx.globalAlpha = a;
      ctx.drawImage(img, x - size / 2, y - size / 2, size, size);
    }
  }

  /* 环绕星带：绕城堡缓慢流转 */
  function drawOrbits(time) {
    const zs = Math.sqrt(zoom);
    for (let b = 0; b < orbitBands.length; b++) {
      const band = orbitBands[b];
      const be = orbitE[b] || orbitE[1];
      const grow = 0.1 + 0.9 * be;
      const items = band.items;
      for (let i = 0; i < items.length; i++) {
        const p = items[i];
        const a = p.a0 + time * band.spd;
        const x = Math.cos(a) * band.R * grow;
        const z = Math.sin(a) * band.R * band.tilt * grow;
        const y = band.y + Math.sin(a * 2 + p.ph) * p.wob;
        project(x, y, z);
        const k = _k;
        if (_sx < -60 || _sx > W + 60 || _sy < -80 || _sy > H + 80) continue;

        let al = p.b * (0.55 + 0.45 * Math.sin(time * p.sp + p.tw));
        al *= 0.75 + (k - 0.92) * 1.6;
        al *= 0.06 + 0.94 * be;
        if (al <= 0.015) continue;
        if (al > 1) al = 1;

        let size, img;
        if (p.st) {
          size = p.s * k * 2.8 * zs;
          img = p.tint === 1 ? starPink : (p.tint === 2 ? starBlue : starSprite);
        } else if (!p.g) {
          size = p.s * k * 1.25 * zs;
          img = p.tint === 1 ? sprites[4] : (p.tint === 2 ? sprites[6] : sprites[p.c]);
        } else {
          size = Math.max(1.1, p.s * k * 0.8 * zs);
          img = p.tint === 1 ? grainPink : (p.tint === 2 ? grainBlue : grainSprite);
        }
        ctx.globalAlpha = al;
        ctx.drawImage(img, _sx - size / 2, _sy - size / 2, size, size);
      }
    }
  }

  /* 星星线：碎裂的星点拼成的线条 */
  function drawLineStars(time) {
    const zs = Math.sqrt(zoom);
    for (let i = 0; i < lineStars.length; i++) {
      const p = lineStars[i];
      const revealY = castleE * 1000;
      if (p.y > revealY) continue;
      const pe = Math.min(1, (revealY - p.y) / 300);
      const g = 1 - pe;
      project(p.x + p.ox * g, p.y + p.oy * g, p.z + p.oz * g);
      const k = _k, x = _sx, y = _sy;
      if (x < -50 || x > W + 50 || y < -70 || y > H + 70) continue;

      let a = p.b;
      if (p.e >= 0) {
        const ed = edgePaths[p.e];
        const d1 = ed.dir > 0 ? mod(ed.head - p.u, 1) : mod(p.u - ed.head, 1);
        const d2 = ed.dir > 0 ? mod(ed.head2 - p.u, 1) : mod(p.u - ed.head2, 1);
        a += Math.exp(-d1 * 5.5) * 1.0 + Math.exp(-d2 * 7.5) * 0.55;
      }
      a *= 0.5 + 0.5 * Math.sin(time * p.sp + p.tw);
      a *= 0.82 + (k - 0.92) * 1.6;
      a *= 0.08 + 0.92 * pe;
      if (a <= 0.012) continue;
      if (a > 1) a = 1;

      let size, img;
      if (p.kind === 2) {
        size = p.s * k * 3.2 * zs;
        img = p.tint === 1 ? starPink : (p.tint === 2 ? starBlue : starSprite);
      } else if (p.kind === 0) {
        size = Math.max(1.4, p.s * k * 0.75 * zs);
        img = p.tint === 1 ? grainPink : (p.tint === 2 ? grainBlue : grainSprite);
      } else {
        size = p.s * k * (p.tint ? 1.35 : 1) * zs;
        img = p.tint === 1 ? sprites[4] : (p.tint === 2 ? sprites[6] : sprites[p.c]);
      }
      ctx.globalAlpha = a;
      ctx.drawImage(img, x - size / 2, y - size / 2, size, size);
    }

    // 沿轮廓推进的星芒
    if (castleE < 0.9) return;
    for (let e = 0; e < edgePaths.length; e++) {
      const ed = edgePaths[e];
      for (let h = 0; h < 2; h++) {
        const q = pointAt(ed.pts, ed.cum, h === 0 ? ed.head : ed.head2);
        project(q[0], q[1], q[2]);
        if (_sx < -40 || _sx > W + 40 || _sy < -40 || _sy > H + 40) continue;
        const sz = (h === 0 ? 18 : 12) * _k * zs;
        ctx.globalAlpha = h === 0 ? 0.9 : 0.55;
        ctx.drawImage(starSprite, _sx - sz / 2, _sy - sz / 2, sz, sz);
      }
    }
  }

  function drawSkyStars(time) {
    for (let i = 0; i < skyStars.length; i++) {
      const p = skyStars[i];
      project(p.x, p.y, p.z);
      if (_z > 1150) continue;
      const k = _k, x = _sx, y = _sy;
      if (x < -60 || x > W + 60 || y < -80 || y > H + 80) continue;
      let a = p.b * (0.72 + 0.28 * Math.sin(time * p.sp + p.tw));
      if (a <= 0.015) continue;
      const size = Math.max(1.2, p.s * k * 2.1);
      ctx.globalAlpha = a;
      ctx.drawImage(sprites[p.c], x - size / 2, y - size / 2, size, size);
    }
  }

  function drawDust(time, dt) {
    for (let i = 0; i < dust.length; i++) {
      const p = dust[i];
      p.y += p.spd * dt;
      if (p.y > 580) { p.y = -30; p.x = R(-620, 620); p.z = R(-260, 260); }
      project(p.x, p.y, p.z);
      if (_sx < -60 || _sx > W + 60 || _sy < -60 || _sy > H + 60) continue;
      const a = 0.30 * (0.45 + 0.55 * Math.sin(time * p.sp + p.tw));
      if (a <= 0.01) continue;
      const size = p.s * _k * 1.6;
      ctx.globalAlpha = a;
      ctx.drawImage(sprites[p.c], _sx - size / 2, _sy - size / 2, size, size);
    }
  }

  function drawHead(arc, ai) {
    const he = arcE[ai || 0];
    if (he < 0.35) return;
    const zs = Math.sqrt(zoom);
    const heads = [arc.head, arc.head2];
    for (let i = 0; i < 2; i++) {
      const q = bezPt(arc.p, heads[i]);
      project(q[0], q[1], q[2]);
      const halo = 110 * _k * zs;
      ctx.globalAlpha = 0.13 * he;
      ctx.drawImage(sprites[3], _sx - halo / 2, _sy - halo / 2, halo, halo);
      const core = 40 * _k * zs;
      ctx.globalAlpha = 0.9 * he;
      ctx.drawImage(sprites[0], _sx - core / 2, _sy - core / 2, core, core);
    }
  }

  /* ---------------- 主循环 ---------------- */
  let prev = 0;
  function loop(now) {
    const time = now * 0.001;
    let dt = time - prev;
    if (!(dt > 0) || dt > 0.08) dt = 0.016;
    prev = time;

    // 开场：城堡自下而上缓慢聚拢成型，随后星带一条一条展开（全程不转动）
    if (!startTime) startTime = time;
    tl = Math.min(1, (time - startTime) / 22);
    const easeIO = (v) => (v < 0.5 ? 4 * v * v * v : 1 - Math.pow(-2 * v + 2, 3) / 2);
    const cl = (v) => Math.min(1, Math.max(0, v));
    castleE = easeIO(cl((tl - 0.02) / 0.53));
    orbitE[0] = easeIO(cl((tl - 0.55) / 0.13));
    orbitE[1] = easeIO(cl((tl - 0.64) / 0.13));
    arcE[0] = easeIO(cl((tl - 0.74) / 0.12));
    arcE[1] = easeIO(cl((tl - 0.85) / 0.13));
    introE = Math.max(castleE, orbitE[0], orbitE[1], arcE[0], arcE[1]);
    SZ = 1 + 0.22 * (1 - castleE);

    // 轨道相机：单指/鼠标旋转，双指缩放平移
    if (!pointers.size && introE > 0.995) targetYaw += dt * 0.07;
    const ease = Math.min(1, dt * 9);
    yaw += (targetYaw - yaw) * ease;
    pitch += (targetPitch - pitch) * ease;
    if (pitch < -1.0) pitch = -1.0;
    if (pitch > 1.0) pitch = 1.0;
    zoom += (targetZoom - zoom) * ease;
    panX += (targetPanX - panX) * ease;
    panY += (targetPanY - panY) * ease;
    cyaw = Math.cos(yaw); syaw = Math.sin(yaw);
    cpit = Math.cos(pitch); spit = Math.sin(pitch);

    // 流星沿边缘推进
    for (let e = 0; e < edgePaths.length; e++) {
      const ed = edgePaths[e];
      ed.head = mod(ed.head + ed.speed * dt, 1);
      ed.head2 = mod(ed.head2 + ed.spd2 * dt, 1);
    }

    ctx.setTransform(canvas.width / W, 0, 0, canvas.height / H, 0, 0);
    ctx.clearRect(0, 0, W, H);
    ctx.globalCompositeOperation = 'lighter';

    drawSkyStars(time);                          // 3D 虚空星场
    drawPts(arcs[0].pts, time, arcs[0], 0);      // 后方弧线星线
    drawPts(pts, time, null);                    // 城堡粒子
    drawOrbits(time);                            // 环绕流动星带
    drawLineStars(time);                         // 星星线（轮廓环 / 肋 / 边）
    drawPts(arcs[1].pts, time, arcs[1], 1);      // 前方弧线星线
    drawDust(time, dt);
    drawHead(arcs[0], 0);
    drawHead(arcs[1], 1);

    ctx.globalAlpha = 1;
    requestAnimationFrame(loop);
  }

  /* ---------------- 事件：拖动旋转 ---------------- */
  let lastX = 0, lastY = 0;
  const pointers = new Map();
  let pinchDist = 1, pinchZoom = 1, pinchMidX = 0, pinchMidY = 0, panBaseX = 0, panBaseY = 0;

  const plist = () => Array.from(pointers.values());

  window.addEventListener('pointerdown', (e) => {
    pointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
    document.body.style.cursor = 'grabbing';
    lastX = e.clientX;
    lastY = e.clientY;
    if (pointers.size === 2) {
      const a = plist();
      pinchDist = Math.hypot(a[0].x - a[1].x, a[0].y - a[1].y) || 1;
      pinchZoom = targetZoom;
      pinchMidX = (a[0].x + a[1].x) / 2;
      pinchMidY = (a[0].y + a[1].y) / 2;
      panBaseX = targetPanX;
      panBaseY = targetPanY;
    }
  });

  window.addEventListener('pointermove', (e) => {
    const p = pointers.get(e.pointerId);
    if (!p) return;
    p.x = e.clientX;
    p.y = e.clientY;

    // 双指：捏合缩放 + 平移视角
    if (pointers.size >= 2) {
      const a = plist();
      const d = Math.hypot(a[0].x - a[1].x, a[0].y - a[1].y) || 1;
      const mx2 = (a[0].x + a[1].x) / 2;
      const my2 = (a[0].y + a[1].y) / 2;
      targetZoom = Math.max(0.5, Math.min(6, pinchZoom * (d / pinchDist)));
      targetPanX = panBaseX + (mx2 - pinchMidX);
      targetPanY = panBaseY + (my2 - pinchMidY);
      return;
    }

    // 单指 / 鼠标：旋转视角（可仰视到顶部）
    const dx = e.clientX - lastX;
    const dy = e.clientY - lastY;
    lastX = e.clientX;
    lastY = e.clientY;
    targetYaw += dx * 0.0075;
    targetPitch += dy * 0.005;
    if (targetPitch < -1.0) targetPitch = -1.0;
    if (targetPitch > 1.0) targetPitch = 1.0;
  });

  const stopPointer = (e) => {
    pointers.delete(e.pointerId);
    const rest = plist();
    if (rest.length === 1) {
      lastX = rest[0].x;
      lastY = rest[0].y;
    }
    if (pointers.size === 0) document.body.style.cursor = 'grab';
  };
  window.addEventListener('pointerup', stopPointer);
  window.addEventListener('pointercancel', stopPointer);
  window.addEventListener('blur', () => pointers.clear());

  window.addEventListener('wheel', (e) => {
    e.preventDefault();
    targetZoom = Math.max(0.5, Math.min(6, targetZoom * (e.deltaY > 0 ? 0.92 : 1.08)));
  }, { passive: false });

  window.addEventListener('resize', resize);
  window.addEventListener('orientationchange', () => setTimeout(resize, 120));

  resize();
  requestAnimationFrame(loop);
})();
</script>


<div data-trae-edit-ui="true" class="trae-image-download-btn" title="Download image" style="position: fixed; display: none; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 6px; background: var(--trae-bg-menu, #222427); border: 1px solid var(--trae-border-l2, rgba(255,255,255,0.12)); box-shadow: var(--trae-floating-shadow, 0px 2px 8px 0px rgba(0,0,0,0.2)); color: var(--trae-icon-default, #f5f9fe); cursor: pointer; z-index: 89990; transition: background 0.15s; pointer-events: auto;"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M8 2v8m0 0L5 7m3 3l3-3M3 12h10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"></path>
    </svg></div></body></html>
