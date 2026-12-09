<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>RideQueue — Fleet Operations & Dispatch Command Center</title>
  <style>
    :root {
      --bg-canvas: #f1f5f9;
      --bg-surface: #ffffff;
      --bg-subtle: #f8fafc;
      --bg-nav: #090d16;
      --bg-nav-elevated: #111827;
      --ink-primary: #0f172a;
      --ink-secondary: #475569;
      --ink-muted: #64748b;
      --ink-inverse: #f8fafc;
      --border-subtle: #e2e8f0;
      --border-strong: #cbd5e1;
      --accent-amber: #d97706;
      --accent-amber-bright: #f59e0b;
      --accent-amber-soft: rgba(217, 119, 6, 0.08);
      --accent-amber-border: rgba(217, 119, 6, 0.28);
      --status-idle: #059669;
      --status-idle-bg: #ecfdf5;
      --status-idle-border: #a7f3d0;
      --status-busy: #dc2626;
      --status-busy-bg: #fef2f2;
      --status-busy-border: #fecaca;
      --radius-sm: 6px;
      --radius-md: 10px;
      --radius-lg: 14px;
      --shadow-xs: 0 1px 2px rgba(15, 23, 42, 0.04);
      --shadow-sm: 0 2px 6px rgba(15, 23, 42, 0.05);
      --font-sans: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: var(--font-sans);
      background-color: var(--bg-canvas);
      color: var(--ink-primary);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
      min-height: 100vh;
    }

    /* Top Command Bar */
    .topbar {
      background: var(--bg-nav);
      color: var(--ink-inverse);
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      position: sticky;
      top: 0;
      z-index: 40;
    }

    .topbar-inner {
      max-width: 1440px;
      margin: 0 auto;
      padding: 0 24px;
      height: 60px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .brand-lockup {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .medallion-mark {
      width: 34px;
      height: 34px;
      border-radius: 8px;
      background: linear-gradient(180deg, #fbbf24 0%, #d97706 100%);
      color: #090d16;
      display: grid;
      place-items: center;
      font-family: var(--font-mono);
      font-weight: 800;
      font-size: 13px;
      letter-spacing: -0.03em;
      box-shadow: inset 0 1px 0 rgba(255,255,255,0.45), 0 1px 3px rgba(0,0,0,0.4);
      flex-shrink: 0;
    }

    .brand-titles {
      display: flex;
      flex-direction: column;
    }

    .brand-name {
      font-size: 15px;
      font-weight: 700;
      letter-spacing: -0.015em;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .brand-code {
      font-family: var(--font-mono);
      font-size: 10px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: #fbbf24;
      background: rgba(245, 158, 11, 0.14);
      border: 1px solid rgba(245, 158, 11, 0.3);
      padding: 1px 6px;
      border-radius: 4px;
    }

    .brand-sub {
      font-size: 11px;
      color: #94a3b8;
      letter-spacing: 0.01em;
    }

    .telemetry-strip {
      display: flex;
      align-items: center;
      gap: 18px;
      font-family: var(--font-mono);
      font-size: 12px;
    }

    .live-indicator {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 4px 10px;
      border-radius: 999px;
      background: var(--bg-nav-elevated);
      border: 1px solid rgba(255,255,255,0.1);
      color: #e2e8f0;
      font-size: 11px;
      font-weight: 600;
    }

    .status-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: #10b981;
      box-shadow: 0 0 8px rgba(16, 185, 129, 0.8);
    }

    .status-dot.paused {
      background: #f59e0b;
      box-shadow: 0 0 8px rgba(245, 158, 11, 0.6);
    }

    .clock-readout {
      color: #cbd5e1;
    }

    .clock-readout strong {
      color: #ffffff;
      font-weight: 600;
    }

    /* Fleet Banner */
    .fleet-banner {
      background: var(--bg-surface);
      border-bottom: 1px solid var(--border-subtle);
    }

    .fleet-banner-inner {
      max-width: 1440px;
      margin: 0 auto;
      padding: 18px 24px;
      display: grid;
      grid-template-columns: 1.35fr 1fr;
      gap: 24px;
      align-items: center;
    }

    @media (max-width: 960px) {
      .fleet-banner-inner {
        grid-template-columns: 1fr;
      }
    }

    .banner-eyebrow {
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--accent-amber);
      margin-bottom: 4px;
    }

    .banner-heading {
      font-size: 20px;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: var(--ink-primary);
      margin-bottom: 4px;
    }

    .banner-desc {
      font-size: 13px;
      color: var(--ink-secondary);
      max-width: 66ch;
    }

    .banner-schematic {
      background: var(--bg-subtle);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 10px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .schematic-meta {
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .schematic-tag {
      font-family: var(--font-mono);
      font-size: 10px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--ink-muted);
    }

    .schematic-title {
      font-size: 12px;
      font-weight: 600;
      color: var(--ink-primary);
    }

    .schematic-sub {
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--ink-secondary);
    }

    /* Main Workspace Container */
    .workspace {
      max-width: 1440px;
      margin: 0 auto;
      padding: 20px 24px 48px;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    /* Control Deck */
    .control-deck {
      background: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow-xs);
      overflow: hidden;
    }

    .transport-bar {
      padding: 14px 20px;
      background: var(--bg-subtle);
      border-bottom: 1px solid var(--border-subtle);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
    }

    .transport-group {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }

    .btn {
      font-family: var(--font-sans);
      font-size: 12.5px;
      font-weight: 600;
      padding: 7px 14px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-strong);
      background: var(--bg-surface);
      color: var(--ink-primary);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: background-color 0.15s ease, border-color 0.15s ease, transform 0.08s ease;
    }

    .btn:hover:not(:disabled) {
      background: #f8fafc;
      border-color: #94a3b8;
    }

    .btn:active:not(:disabled) {
      transform: translateY(1px);
    }

    .btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .btn-primary {
      background: var(--ink-primary);
      border-color: var(--ink-primary);
      color: #ffffff;
    }

    .btn-primary:hover:not(:disabled) {
      background: #1e293b;
      border-color: #1e293b;
    }

    .segmented {
      display: inline-flex;
      background: #e2e8f0;
      padding: 2px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-subtle);
    }

    .seg-btn {
      font-family: var(--font-mono);
      font-size: 11.5px;
      font-weight: 600;
      padding: 5px 11px;
      border: none;
      background: transparent;
      color: var(--ink-secondary);
      border-radius: 4px;
      cursor: pointer;
      transition: all 0.14s ease;
    }

    .seg-btn.active {
      background: var(--bg-surface);
      color: var(--ink-primary);
      box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08);
    }

    .seg-btn.active.amber {
      background: var(--ink-primary);
      color: #fbbf24;
    }

    .control-label-inline {
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--ink-muted);
      margin-right: 4px;
    }

    .parameters-grid {
      padding: 16px 20px;
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 18px;
    }

    @media (max-width: 1180px) {
      .parameters-grid {
        grid-template-columns: repeat(3, minmax(0, 1fr));
      }
    }

    @media (max-width: 680px) {
      .parameters-grid {
        grid-template-columns: 1fr;
      }
    }

    .param-item {
      display: flex;
      flex-direction: column;
      gap: 7px;
      padding-right: 12px;
      border-right: 1px solid var(--border-subtle);
    }

    .param-item:last-child {
      border-right: none;
      padding-right: 0;
    }

    @media (max-width: 1180px) {
      .param-item {
        border-right: none;
        padding-right: 0;
      }
    }

    .param-header {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      gap: 8px;
    }

    .param-name {
      font-size: 12px;
      font-weight: 600;
      color: var(--ink-secondary);
    }

    .param-value {
      font-family: var(--font-mono);
      font-size: 12.5px;
      font-weight: 700;
      color: var(--ink-primary);
      background: var(--bg-subtle);
      border: 1px solid var(--border-subtle);
      padding: 1px 7px;
      border-radius: 4px;
    }

    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 5px;
      background: #e2e8f0;
      border-radius: 999px;
      outline: none;
      cursor: pointer;
    }

    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 15px;
      height: 15px;
      border-radius: 50%;
      background: var(--ink-primary);
      border: 2px solid #ffffff;
      box-shadow: 0 0 0 1px var(--ink-primary);
      cursor: pointer;
      transition: transform 0.1s ease, background-color 0.15s ease;
    }

    input[type="range"]::-webkit-slider-thumb:hover {
      background: var(--accent-amber);
      box-shadow: 0 0 0 1px var(--accent-amber);
      transform: scale(1.1);
    }

    input[type="range"]::-moz-range-thumb {
      width: 15px;
      height: 15px;
      border-radius: 50%;
      background: var(--ink-primary);
      border: 2px solid #ffffff;
      box-shadow: 0 0 0 1px var(--ink-primary);
      cursor: pointer;
    }

    .range-scale {
      display: flex;
      justify-content: space-between;
      font-family: var(--font-mono);
      font-size: 10px;
      color: var(--ink-muted);
    }

    /* KPI Telemetry Strip */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(6, minmax(0, 1fr));
      gap: 12px;
    }

    @media (max-width: 1180px) {
      .kpi-grid {
        grid-template-columns: repeat(3, minmax(0, 1fr));
      }
    }

    @media (max-width: 600px) {
      .kpi-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    .kpi-card {
      background: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 14px 16px;
      box-shadow: var(--shadow-xs);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 8px;
    }

    .kpi-card.accent-top {
      border-top: 2px solid var(--accent-amber);
    }

    .kpi-label {
      font-family: var(--font-mono);
      font-size: 10.5px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--ink-muted);
    }

    .kpi-number {
      font-family: var(--font-mono);
      font-size: 24px;
      font-weight: 700;
      letter-spacing: -0.03em;
      color: var(--ink-primary);
      line-height: 1.1;
    }

    .kpi-sub {
      font-size: 11px;
      color: var(--ink-secondary);
    }

    /* Section Panels */
    .panel {
      background: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow-xs);
      overflow: hidden;
    }

    .panel-header {
      padding: 14px 20px;
      border-bottom: 1px solid var(--border-subtle);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .panel-title-wrap {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .panel-title {
      font-size: 14px;
      font-weight: 700;
      letter-spacing: -0.01em;
      color: var(--ink-primary);
    }

    .panel-badge {
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 600;
      padding: 2px 8px;
      border-radius: 999px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-subtle);
      color: var(--ink-secondary);
    }

    .panel-badge.amber {
      background: var(--accent-amber-soft);
      border-color: var(--accent-amber-border);
      color: var(--accent-amber);
    }

    .panel-meta {
      font-family: var(--font-mono);
      font-size: 11.5px;
      color: var(--ink-muted);
    }

    /* Queue Lane */
    .queue-stage {
      padding: 18px 20px;
      background: var(--bg-subtle);
      min-height: 168px;
      display: flex;
      align-items: stretch;
      overflow-x: auto;
      gap: 12px;
      scroll-behavior: smooth;
    }

    .queue-track {
      display: flex;
      align-items: stretch;
      gap: 12px;
      min-height: 132px;
    }

    .empty-state {
      width: 100%;
      min-height: 132px;
      border: 1px dashed var(--border-strong);
      border-radius: var(--radius-md);
      background: var(--bg-surface);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
      color: var(--ink-muted);
      font-size: 13px;
      padding: 20px;
      text-align: center;
    }

    .empty-state code {
      font-family: var(--font-mono);
      font-size: 11px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-subtle);
      padding: 1px 6px;
      border-radius: 4px;
      color: var(--ink-secondary);
    }

    /* Rider Card */
    @keyframes riderEnter {
      from {
        opacity: 0;
        transform: translateX(18px) scale(0.98);
      }
      to {
        opacity: 1;
        transform: translateX(0) scale(1);
      }
    }

    .rider-card {
      flex: 0 0 216px;
      background: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 12px 13px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
      box-shadow: var(--shadow-xs);
      animation: riderEnter 0.24s cubic-bezier(0.22, 1, 0.36, 1) forwards;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .rider-card.next-up {
      border-color: var(--accent-amber);
      box-shadow: 0 0 0 1px rgba(217, 119, 6, 0.2), var(--shadow-sm);
    }

    .rider-card.priority-high {
      border-top: 3px solid var(--accent-amber);
    }

    .rider-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .rider-identity {
      display: flex;
      align-items: center;
      gap: 9px;
      min-width: 0;
    }

    .monogram {
      width: 30px;
      height: 30px;
      border-radius: 6px;
      background: var(--ink-primary);
      color: #ffffff;
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 700;
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }

    .monogram.priority {
      background: var(--accent-amber);
      color: #ffffff;
    }

    .rider-name-group {
      min-width: 0;
    }

    .rider-name {
      font-size: 13px;
      font-weight: 700;
      color: var(--ink-primary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .rider-id {
      font-family: var(--font-mono);
      font-size: 10.5px;
      color: var(--ink-muted);
    }

    .head-pill {
      font-family: var(--font-mono);
      font-size: 9.5px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      padding: 2px 6px;
      border-radius: 4px;
      background: var(--accent-amber-soft);
      color: var(--accent-amber);
      border: 1px solid var(--accent-amber-border);
      flex-shrink: 0;
    }

    .rider-meta {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .rider-zone {
      font-size: 11.5px;
      color: var(--ink-secondary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .rider-zone strong {
      font-weight: 600;
      color: var(--ink-primary);
    }

    .tier-tag {
      display: inline-flex;
      align-items: center;
      width: fit-content;
      font-family: var(--font-mono);
      font-size: 10px;
      font-weight: 600;
      padding: 2px 7px;
      border-radius: 4px;
      background: var(--bg-subtle);
      color: var(--ink-secondary);
      border: 1px solid var(--border-subtle);
    }

    .tier-tag.premium {
      background: var(--accent-amber-soft);
      color: #b45309;
      border-color: var(--accent-amber-border);
    }

    .tier-tag.access {
      background: #eff6ff;
      color: #1d4ed8;
      border-color: #bfdbfe;
    }

    .patience-wrap {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .patience-row {
      display: flex;
      justify-content: space-between;
      font-family: var(--font-mono);
      font-size: 10.5px;
      color: var(--ink-secondary);
    }

    .patience-bar {
      height: 4px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }

    .patience-fill {
      height: 100%;
      background: var(--status-idle);
      border-radius: 999px;
      transition: width 0.15s linear, background-color 0.2s ease;
    }

    .patience-fill.warn {
      background: #d97706;
    }

    .patience-fill.critical {
      background: var(--status-busy);
    }

    /* Split Lower Section: Fleet Servers + Live Telemetry Chart */
    .operations-split {
      display: grid;
      grid-template-columns: 1.35fr 1fr;
      gap: 20px;
      align-items: start;
    }

    @media (max-width: 1120px) {
      .operations-split {
        grid-template-columns: 1fr;
      }
    }

    .fleet-legend {
      display: flex;
      align-items: center;
      gap: 12px;
      font-family: var(--font-mono);
      font-size: 11px;
    }

    .legend-item {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      color: var(--ink-secondary);
    }

    .legend-swatch {
      width: 8px;
      height: 8px;
      border-radius: 2px;
    }

    .legend-swatch.idle { background: var(--status-idle); }
    .legend-swatch.busy { background: var(--status-busy); }

    .drivers-grid {
      padding: 18px 20px;
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
      gap: 12px;
    }

    .driver-card {
      border-radius: var(--radius-md);
      padding: 12px 14px;
      border: 1px solid var(--status-idle-border);
      background: var(--status-idle-bg);
      display: flex;
      flex-direction: column;
      gap: 10px;
      transition: background-color 0.2s ease, border-color 0.2s ease;
    }

    .driver-card.busy {
      border-color: var(--status-busy-border);
      background: var(--status-busy-bg);
    }

    .driver-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .driver-unit-info {
      display: flex;
      align-items: center;
      gap: 9px;
    }

    .cab-icon-box {
      width: 34px;
      height: 24px;
      border-radius: 5px;
      background: #ffffff;
      border: 1px solid rgba(15, 23, 42, 0.12);
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }

    .driver-unit-id {
      font-family: var(--font-mono);
      font-size: 12px;
      font-weight: 700;
      color: var(--ink-primary);
    }

    .driver-medallion {
      font-family: var(--font-mono);
      font-size: 10px;
      color: var(--ink-muted);
    }

    .state-badge {
      font-family: var(--font-mono);
      font-size: 10px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      padding: 2px 7px;
      border-radius: 4px;
      background: #ffffff;
      color: var(--status-idle);
      border: 1px solid var(--status-idle-border);
    }

    .driver-card.busy .state-badge {
      color: var(--status-busy);
      border-color: var(--status-busy-border);
    }

    .driver-detail {
      min-height: 36px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      gap: 3px;
    }

    .driver-rider-line {
      font-size: 12px;
      font-weight: 600;
      color: var(--ink-primary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .driver-eta-line {
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--ink-secondary);
    }

    .trip-progress-track {
      height: 4px;
      background: rgba(15, 23, 42, 0.08);
      border-radius: 999px;
      overflow: hidden;
    }

    .trip-progress-fill {
      height: 100%;
      width: 0%;
      background: var(--status-idle);
      border-radius: 999px;
      transition: width 0.15s linear;
    }

    .driver-card.busy .trip-progress-fill {
      background: var(--status-busy);
    }

    /* Chart Panel */
    .chart-body {
      padding: 18px 20px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .canvas-frame {
      position: relative;
      width: 100%;
      height: 250px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      overflow: hidden;
    }

    canvas#queueChart {
      width: 100%;
      height: 100%;
      display: block;
    }

    .chart-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--ink-secondary);
    }

    /* Event Log Drawer / Strip */
    .event-log {
      padding: 12px 20px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      max-height: 156px;
      overflow-y: auto;
      font-family: var(--font-mono);
      font-size: 11.5px;
    }

    .log-row {
      display: flex;
      align-items: baseline;
      gap: 10px;
      color: var(--ink-secondary);
      padding: 2px 0;
      border-bottom: 1px solid #f1f5f9;
    }

    .log-row:last-child {
      border-bottom: none;
    }

    .log-time {
      color: var(--ink-muted);
      flex-shrink: 0;
    }

    .log-tag {
      font-size: 10px;
      font-weight: 700;
      padding: 1px 5px;
      border-radius: 3px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-subtle);
      color: var(--ink-primary);
      flex-shrink: 0;
    }

    .log-tag.dispatch {
      background: var(--status-idle-bg);
      border-color: var(--status-idle-border);
      color: var(--status-idle);
    }

    .log-tag.renege {
      background: var(--status-busy-bg);
      border-color: var(--status-busy-border);
      color: var(--status-busy);
    }

    .log-tag.arrive {
      background: var(--accent-amber-soft);
      border-color: var(--accent-amber-border);
      color: var(--accent-amber);
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand-lockup">
        <div class="medallion-mark" aria-hidden="true">RQ</div>
        <div class="brand-titles">
          <div class="brand-name">
            <span>RideQueue</span>
            <span class="brand-code">Dispatch Ops</span>
          </div>
          <span class="brand-sub">Queuing Theory &amp; Fleet Allocation Simulator</span>
        </div>
      </div>

      <div class="telemetry-strip">
        <div class="live-indicator" id="simStatusBadge">
          <span class="status-dot" id="simStatusDot"></span>
          <span id="simStatusText">ACTIVE</span>
        </div>
        <div class="clock-readout">
          ELAPSED <strong id="simClock">00:00.0</strong>
        </div>
      </div>
    </div>
  </header>

  <section class="fleet-banner" aria-label="Fleet overview">
    <div class="fleet-banner-inner">
      <div>
        <div class="banner-eyebrow">Metropolitan Medallion &amp; Ride-Share Control</div>
        <h1 class="banner-heading">Dispatch Queue &amp; Multi-Server Utilization Console</h1>
        <p class="banner-desc">
          Evaluate service latency, reneging thresholds, and driver utilization across FIFO and priority-weighted dispatch policies under adjustable arrival and trip durations.
        </p>
      </div>

      <div class="banner-schematic">
        <div class="schematic-meta">
          <span class="schematic-tag">Active Fleet Unit</span>
          <span class="schematic-title">NYC Medallion Cab — Class M-1</span>
          <span class="schematic-sub">Policy: <strong id="bannerPolicyLabel">FIFO</strong> &middot; Server Pool: <strong id="bannerServerCount">4 Units</strong></span>
        </div>
        <svg width="132" height="52" viewBox="0 0 132 52" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Medallion taxi schematic">
          <line x1="6" y1="47" x2="126" y2="47" stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="4 3"/>
          <rect x="52" y="9" width="22" height="7" rx="2" fill="#0f172a"/>
          <rect x="54" y="10.5" width="18" height="4" rx="1" fill="#f59e0b"/>
          <path d="M24 31L34 17C36 14.5 39 13.5 42 13.5H76C80 13.5 83.5 15 86 18L95 28L113 30C116.5 30.5 119 33 119 36.5V41H16V36.5C16 33.5 19.5 31.5 24 31Z" fill="#f59e0b" stroke="#0f172a" stroke-width="1.5" stroke-linejoin="round"/>
          <path d="M37 18.5H57V28H29L37 18.5Z" fill="#1e293b"/>
          <path d="M61 18.5H75.5C78 18.5 80 19.5 81.8 21.5L87.5 28H61V18.5Z" fill="#1e293b"/>
          <rect x="20" y="32" width="94" height="3.2" fill="#0f172a"/>
          <rect x="24" y="32" width="4" height="1.6" fill="#f8fafc"/>
          <rect x="32" y="33.6" width="4" height="1.6" fill="#f8fafc"/>
          <rect x="40" y="32" width="4" height="1.6" fill="#f8fafc"/>
          <rect x="48" y="33.6" width="4" height="1.6" fill="#f8fafc"/>
          <rect x="56" y="32" width="4" height="1.6" fill="#f8fafc"/>
          <rect x="64" y="33.6" width="4" height="1.6" fill="#f8fafc"/>
          <rect x="72" y="32" width="4" height="1.6" fill="#f8fafc"/>
          <rect x="80" y="33.6" width="4" height="1.6" fill="#f8fafc"/>
          <rect x="88" y="32" width="4" height="1.6" fill="#f8fafc"/>
          <rect x="96" y="33.6" width="4" height="1.6" fill="#f8fafc"/>
          <circle cx="37" cy="41" r="7.5" fill="#0f172a"/>
          <circle cx="37" cy="41" r="3.5" fill="#e2e8f0"/>
          <circle cx="99" cy="41" r="7.5" fill="#0f172a"/>
          <circle cx="99" cy="41" r="3.5" fill="#e2e8f0"/>
          <rect x="114" y="33" width="4" height="4" rx="1" fill="#fef3c7"/>
        </svg>
      </div>
    </div>
  </section>

  <main class="workspace">
    <section class="control-deck" aria-label="Simulation controls and parameters">
      <div class="transport-bar">
        <div class="transport-group">
          <button type="button" class="btn btn-primary" id="btnStart">Start</button>
          <button type="button" class="btn" id="btnPause" disabled>Pause</button>
          <button type="button" class="btn" id="btnReset">Reset</button>
        </div>

        <div class="transport-group">
          <span class="control-label-inline">Queue Mode</span>
          <div class="segmented" role="group" aria-label="Queue discipline mode">
            <button type="button" class="seg-btn active" id="modeFifo" data-mode="FIFO">FIFO</button>
            <button type="button" class="seg-btn" id="modePriority" data-mode="PRIORITY">PRIORITY</button>
          </div>

          <span class="control-label-inline" style="margin-left: 8px;">Speed</span>
          <div class="segmented" role="group" aria-label="Simulation speed">
            <button type="button" class="seg-btn active amber" data-speed="1">1x</button>
            <button type="button" class="seg-btn" data-speed="2">2x</button>
            <button type="button" class="seg-btn" data-speed="5">5x</button>
          </div>
        </div>
      </div>

      <div class="parameters-grid">
        <div class="param-item">
          <div class="param-header">
            <label class="param-name" for="arrivalSlider">Arrival Rate</label>
            <span class="param-value" id="arrivalVal">12 / min</span>
          </div>
          <input type="range" id="arrivalSlider" min="2" max="40" step="1" value="12" />
          <div class="range-scale"><span>2/m</span><span>20/m</span><span>40/m</span></div>
        </div>

        <div class="param-item">
          <div class="param-header">
            <label class="param-name" for="driversSlider">Active Drivers</label>
            <span class="param-value" id="driversVal">4</span>
          </div>
          <input type="range" id="driversSlider" min="1" max="10" step="1" value="4" />
          <div class="range-scale"><span>1</span><span>5</span><span>10</span></div>
        </div>

        <div class="param-item">
          <div class="param-header">
            <label class="param-name" for="minRideSlider">Min Ride Duration</label>
            <span class="param-value" id="minRideVal">6.0s</span>
          </div>
          <input type="range" id="minRideSlider" min="2" max="20" step="1" value="6" />
          <div class="range-scale"><span>2s</span><span>11s</span><span>20s</span></div>
        </div>

        <div class="param-item">
          <div class="param-header">
            <label class="param-name" for="maxRideSlider">Max Ride Duration</label>
            <span class="param-value" id="maxRideVal">14.0s</span>
          </div>
          <input type="range" id="maxRideSlider" min="5" max="35" step="1" value="14" />
          <div class="range-scale"><span>5s</span><span>20s</span><span>35s</span></div>
        </div>

        <div class="param-item">
          <div class="param-header">
            <label class="param-name" for="patienceSlider">Patience Limit</label>
            <span class="param-value" id="patienceVal">18.0s</span>
          </div>
          <input type="range" id="patienceSlider" min="5" max="45" step="1" value="18" />
          <div class="range-scale"><span>5s</span><span>25s</span><span>45s</span></div>
        </div>
      </div>
    </section>

    <section class="kpi-grid" aria-label="Live queue statistics">
      <div class="kpi-card accent-top">
        <span class="kpi-label">Queue Length</span>
        <span class="kpi-number" id="statQueueLen">0</span>
        <span class="kpi-sub">Riders waiting dispatch</span>
      </div>

      <div class="kpi-card">
        <span class="kpi-label">Avg Wait Time</span>
        <span class="kpi-number" id="statAvgWait">0.0s</span>
        <span class="kpi-sub">Across assigned &amp; exited</span>
      </div>

      <div class="kpi-card">
        <span class="kpi-label">Longest Wait</span>
        <span class="kpi-number" id="statMaxWait">0.0s</span>
        <span class="kpi-sub">Peak observed delay</span>
      </div>

      <div class="kpi-card">
        <span class="kpi-label">Riders Served</span>
        <span class="kpi-number" id="statServed">0</span>
        <span class="kpi-sub">Dispatched to cabs</span>
      </div>

      <div class="kpi-card">
        <span class="kpi-label">Driver Utilization</span>
        <span class="kpi-number" id="statUtil">0%</span>
        <span class="kpi-sub">Active / total server time</span>
      </div>

      <div class="kpi-card">
        <span class="kpi-label">Gave Up (Reneged)</span>
        <span class="kpi-number" id="statReneged">0</span>
        <span class="kpi-sub">Exceeded patience limit</span>
      </div>
    </section>

    <section class="panel" aria-label="Rider queue">
      <div class="panel-header">
        <div class="panel-title-wrap">
          <h2 class="panel-title">Rider Pickup Queue</h2>
          <span class="panel-badge amber" id="queuePolicyBadge">FIFO ORDER</span>
          <span class="panel-badge" id="queueCountBadge">0 IN QUEUE</span>
        </div>
        <div class="panel-meta">HEAD (Next Dispatch) &rarr; TAIL (Newest Arrival)</div>
      </div>

      <div class="queue-stage" id="queueStage">
        <div class="queue-track" id="queueTrack"></div>
      </div>
    </section>

    <section class="operations-split">
      <div class="panel" aria-label="Driver servers">
        <div class="panel-header">
          <div class="panel-title-wrap">
            <h2 class="panel-title">Dispatch Fleet (Servers)</h2>
            <span class="panel-badge" id="fleetSummaryBadge">0 IDLE / 4 BUSY</span>
          </div>
          <div class="fleet-legend">
            <span class="legend-item"><span class="legend-swatch idle"></span>Idle</span>
            <span class="legend-item"><span class="legend-swatch busy"></span>Busy</span>
          </div>
        </div>

        <div class="drivers-grid" id="driversGrid"></div>
      </div>

      <div class="panel" aria-label="Queue length over time chart">
        <div class="panel-header">
          <div class="panel-title-wrap">
            <h2 class="panel-title">Queue Length Telemetry</h2>
            <span class="panel-badge" id="chartPeakBadge">PEAK: 0</span>
          </div>
          <div class="panel-meta">60s Rolling Window</div>
        </div>

        <div class="chart-body">
          <div class="canvas-frame">
            <canvas id="queueChart"></canvas>
          </div>
          <div class="chart-footer">
            <span>Series: L(t) Waiting Riders</span>
            <span id="chartCurrentReadout">Current: 0</span>
          </div>
        </div>
      </div>
    </section>

    <section class="panel" aria-label="Dispatch event log">
      <div class="panel-header">
        <div class="panel-title-wrap">
          <h2 class="panel-title">Dispatch Event Log</h2>
          <span class="panel-badge" id="logCountBadge">0 EVENTS</span>
        </div>
        <div class="panel-meta">Recent Arrivals, Dispatches &amp; Reneges</div>
      </div>
      <div class="event-log" id="eventLog">
        <div class="log-row">
          <span class="log-time">00:00.0</span>
          <span class="log-tag">SYSTEM</span>
          <span>Simulator initialized. Press Start to begin dispatch operations.</span>
        </div>
      </div>
    </section>
  </main>

  <script>
    /**
     * Queue Data Structure (FIFO: First-In, First-Out)
     */
    class Queue {
      constructor() {
        this._items = [];
        this._head = 0;
      }

      enqueue(item) {
        this._items.push(item);
      }

      dequeue() {
        if (this.isEmpty()) return null;
        const item = this._items[this._head];
        this._head += 1;

        if (this._head > 64 && this._head * 2 >= this._items.length) {
          this._items = this._items.slice(this._head);
          this._head = 0;
        }
        return item;
      }

      peek() {
        if (this.isEmpty()) return null;
        return this._items[this._head];
      }

      isEmpty() {
        return this._head >= this._items.length;
      }

      size() {
        return this._items.length - this._head;
      }

      toArray() {
        return this._items.slice(this._head);
      }

      removeWhere(predicate) {
        const active = this.toArray().filter((item) => !predicate(item));
        this._items = active;
        this._head = 0;
      }

      clear() {
        this._items = [];
        this._head = 0;
      }
    }

    /**
     * PriorityQueue Data Structure
     */
    class PriorityQueue {
      constructor(comparator) {
        this._comparator = comparator || ((a, b) => {
          if (a.priorityScore !== b.priorityScore) {
            return a.priorityScore - b.priorityScore;
          }
          return a.arrivalTime - b.arrivalTime;
        });
        this._items = [];
      }

      enqueue(item) {
        this._items.push(item);
        this._items.sort(this._comparator);
      }

      dequeue() {
        if (this.isEmpty()) return null;
        return this._items.shift();
      }

      peek() {
        if (this.isEmpty()) return null;
        return this._items[0];
      }

      isEmpty() {
        return this._items.length === 0;
      }

      size() {
        return this._items.length;
      }

      toArray() {
        return this._items.slice();
      }

      removeWhere(predicate) {
        this._items = this._items.filter((item) => !predicate(item));
      }

      clear() {
        this._items = [];
      }
    }

    const RIDER_NAMES = [
      'Maya Lin', 'Devon Brooks', 'Sora Takahashi', 'Elena Rostova',
      'Tariq Al-Mansoor', 'Hannah Kowalski', 'Mateo Silva', 'Priya Nair',
      'Caleb Vance', 'Nadia Okafor', 'Liam Callahan', 'Chloe Moreau',
      'Kenji Watanabe', 'Zoe Castellanos', 'Samir Patel', 'Tessa Lindqvist'
    ];

    const PICKUP_ZONES = [
      'Midtown West', 'JFK Terminal 4', 'Wall St / FiDi', 'Grand Central',
      'Williamsburg Bridge', 'Penn Station', 'SoHo Broadway', 'LaGuardia T-B',
      'Union Square', 'Upper East 72nd'
    ];

    const PRIORITY_TIERS = [
      { key: 'STANDARD', label: 'Standard', score: 2, weight: 0.62 },
      { key: 'PREMIUM', label: 'Premium', score: 1, weight: 0.23 },
      { key: 'ACCESSIBILITY', label: 'Accessibility', score: 0, weight: 0.15 }
    ];

    const state = {
      running: false,
      mode: 'FIFO',
      speed: 1,
      simTime: 0,
      arrivalRatePerMin: 12,
      driverCount: 4,
      minRideSec: 6,
      maxRideSec: 14,
      patienceSec: 18,
      nextArrivalIn: 1.2,
      nextRequestNum: 1,
      fifoQueue: new Queue(),
      priorityQueue: new PriorityQueue(),
      drivers: [],
      waitSamples: [],
      maxWaitSec: 0,
      servedCount: 0,
      renegedCount: 0,
      totalBusyTime: 0,
      history: [{ t: 0, q: 0 }],
      peakQueueLen: 0,
      lastHistorySampleTime: 0,
      logs: []
    };

    const dom = {
      btnStart: document.getElementById('btnStart'),
      btnPause: document.getElementById('btnPause'),
      btnReset: document.getElementById('btnReset'),
      modeFifo: document.getElementById('modeFifo'),
      modePriority: document.getElementById('modePriority'),
      speedBtns: Array.from(document.querySelectorAll('[data-speed]')),
      arrivalSlider: document.getElementById('arrivalSlider'),
      driversSlider: document.getElementById('driversSlider'),
      minRideSlider: document.getElementById('minRideSlider'),
      maxRideSlider: document.getElementById('maxRideSlider'),
      patienceSlider: document.getElementById('patienceSlider'),
      arrivalVal: document.getElementById('arrivalVal'),
      driversVal: document.getElementById('driversVal'),
      minRideVal: document.getElementById('minRideVal'),
      maxRideVal: document.getElementById('maxRideVal'),
      patienceVal: document.getElementById('patienceVal'),
      simStatusDot: document.getElementById('simStatusDot'),
      simStatusText: document.getElementById('simStatusText'),
      simClock: document.getElementById('simClock'),
      bannerPolicyLabel: document.getElementById('bannerPolicyLabel'),
      bannerServerCount: document.getElementById('bannerServerCount'),
      statQueueLen: document.getElementById('statQueueLen'),
      statAvgWait: document.getElementById('statAvgWait'),
      statMaxWait: document.getElementById('statMaxWait'),
      statServed: document.getElementById('statServed'),
      statUtil: document.getElementById('statUtil'),
      statReneged: document.getElementById('statReneged'),
      queuePolicyBadge: document.getElementById('queuePolicyBadge'),
      queueCountBadge: document.getElementById('queueCountBadge'),
      queueTrack: document.getElementById('queueTrack'),
      fleetSummaryBadge: document.getElementById('fleetSummaryBadge'),
      driversGrid: document.getElementById('driversGrid'),
      chartCanvas: document.getElementById('queueChart'),
      chartPeakBadge: document.getElementById('chartPeakBadge'),
      chartCurrentReadout: document.getElementById('chartCurrentReadout'),
      eventLog: document.getElementById('eventLog'),
      logCountBadge: document.getElementById('logCountBadge')
    };

    function getActiveQueue() {
      return state.mode === 'PRIORITY' ? state.priorityQueue : state.fifoQueue;
    }

    function formatClock(seconds) {
      const mins = Math.floor(seconds / 60);
      const rem = seconds % 60;
      const mm = String(mins).padStart(2, '0');
      const ss = rem.toFixed(1).padStart(4, '0');
      return `${mm}:${ss}`;
    }

    function getInitials(name) {
      return name
        .split(' ')
        .map((part) => part[0])
        .join('')
        .slice(0, 2)
        .toUpperCase();
    }

    function pickPriorityTier() {
      const r = Math.random();
      let acc = 0;
      for (const tier of PRIORITY_TIERS) {
        acc += tier.weight;
        if (r <= acc) return tier;
      }
      return PRIORITY_TIERS[0];
    }

    function createRider() {
      const name = RIDER_NAMES[Math.floor(Math.random() * RIDER_NAMES.length)];
      const zone = PICKUP_ZONES[Math.floor(Math.random() * PICKUP_ZONES.length)];
      const tier = pickPriorityTier();
      const idNum = String(state.nextRequestNum++).padStart(3, '0');

      return {
        id: `REQ-${idNum}`,
        name,
        initials: getInitials(name),
        zone,
        tierKey: tier.key,
        tierLabel: tier.label,
        priorityScore: tier.score,
        arrivalTime: state.simTime,
        patienceLimit: state.patienceSec
      };
    }

    function createDriverPool(count) {
      const pool = [];
      for (let i = 1; i <= count; i++) {
        const unitCode = `UNIT-${String(i).padStart(2, '0')}`;
        const medallion = `NYC-${8400 + i * 37}`;
        pool.push({
          id: i,
          unitCode,
          medallion,
          busy: false,
          rider: null,
          tripDuration: 0,
          remainingTime: 0
        });
      }
      return pool;
    }

    function addLog(tagType, tagLabel, message) {
      state.logs.unshift({
        time: formatClock(state.simTime),
        tagType,
        tagLabel,
        message
      });
      if (state.logs.length > 40) {
        state.logs.pop();
      }
    }

    function syncQueuesOnModeSwitch(newMode) {
      if (state.mode === newMode) return;
      const items = getActiveQueue().toArray();
      state.mode = newMode;
      state.fifoQueue.clear();
      state.priorityQueue.clear();

      const sortedByArrival = items.slice().sort((a, b) => a.arrivalTime - b.arrivalTime);
      for (const rider of sortedByArrival) {
        state.fifoQueue.enqueue(rider);
        state.priorityQueue.enqueue(rider);
      }

      addLog('system', 'POLICY', `Switched queue discipline to ${newMode}.`);
      renderAll();
    }

    function sampleNextArrivalInterval() {
      const ratePerSec = Math.max(0.02, state.arrivalRatePerMin / 60);
      const u = Math.max(1e-5, Math.random());
      return -Math.log(u) / ratePerSec;
    }

    function sampleRideDuration() {
      const minVal = Math.min(state.minRideSec, state.maxRideSec);
      const maxVal = Math.max(state.minRideSec, state.maxRideSec);
      return minVal + Math.random() * (maxVal - minVal);
    }

    function dispatchAvailableDrivers() {
      const queue = getActiveQueue();
      for (const driver of state.drivers) {
        if (!driver.busy && !queue.isEmpty()) {
          const rider = queue.dequeue();
          const waitTime = Math.max(0, state.simTime - rider.arrivalTime);
          state.waitSamples.push(waitTime);
          if (waitTime > state.maxWaitSec) state.maxWaitSec = waitTime;

          const duration = sampleRideDuration();
          driver.busy = true;
          driver.rider = rider;
          driver.tripDuration = duration;
          driver.remainingTime = duration;
          state.servedCount += 1;

          addLog(
            'dispatch',
            'DISPATCH',
            `${rider.id} (${rider.name}) assigned to ${driver.unitCode} · Wait ${waitTime.toFixed(1)}s · Trip ${duration.toFixed(1)}s`
          );
        }
      }
    }

    function processPatienceTimeouts() {
      const queue = getActiveQueue();
      const currentItems = queue.toArray();
      const expiredIds = new Set();

      for (const rider of currentItems) {
        const waited = state.simTime - rider.arrivalTime;
        if (waited >= rider.patienceLimit) {
          expiredIds.add(rider.id);
          state.waitSamples.push(waited);
          if (waited > state.maxWaitSec) state.maxWaitSec = waited;
          state.renegedCount += 1;
          addLog(
            'renege',
            'RENEGED',
            `${rider.id} (${rider.name}) left queue after ${waited.toFixed(1)}s wait (limit ${rider.patienceLimit.toFixed(0)}s)`
          );
        }
      }

      if (expiredIds.size > 0) {
        queue.removeWhere((r) => expiredIds.has(r.id));
      }
    }

    function stepSimulation(dt) {
      state.simTime += dt;

      let busyCount = 0;
      for (const d of state.drivers) {
        if (d.busy) busyCount += 1;
      }
      state.totalBusyTime += busyCount * dt;

      for (const d of state.drivers) {
        if (d.busy) {
          d.remainingTime -= dt;
          if (d.remainingTime <= 0) {
            d.busy = false;
            d.rider = null;
            d.tripDuration = 0;
            d.remainingTime = 0;
          }
        }
      }

      state.nextArrivalIn -= dt;
      while (state.nextArrivalIn <= 0) {
        const rider = createRider();
        getActiveQueue().enqueue(rider);
        addLog(
          'arrive',
          'ARRIVAL',
          `${rider.id} · ${rider.name} joined (${rider.tierLabel}, ${rider.zone})`
        );
        state.nextArrivalIn += sampleNextArrivalInterval();
      }

      processPatienceTimeouts();
      dispatchAvailableDrivers();

      const qLen = getActiveQueue().size();
      if (qLen > state.peakQueueLen) {
        state.peakQueueLen = qLen;
      }

      if (state.simTime - state.lastHistorySampleTime >= 0.25) {
        state.history.push({ t: state.simTime, q: qLen });
        state.lastHistorySampleTime = state.simTime;
        const cutoff = state.simTime - 75;
        while (state.history.length > 2 && state.history[0].t < cutoff) {
          state.history.shift();
        }
      }
    }

    function renderCabMiniSvg(isBusy) {
      const roofFill = isBusy ? '#dc2626' : '#059669';
      return `
        <svg width="26" height="16" viewBox="0 0 26 16" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <rect x="9" y="1" width="7" height="2.5" rx="0.8" fill="${roofFill}"/>
          <path d="M4 10.5L7.5 5C8.2 4 9.2 3.5 10.4 3.5H16.5C17.8 3.5 19 4.1 19.8 5.2L22.5 9.5L24.5 10.5V13H2V11.5C2 10.8 2.8 10.5 4 10.5Z" fill="#f59e0b" stroke="#0f172a" stroke-width="1"/>
          <circle cx="7" cy="13.2" r="2.1" fill="#0f172a"/>
          <circle cx="19.5" cy="13.2" r="2.1" fill="#0f172a"/>
        </svg>
      `;
    }

    function renderKPIs() {
      const qLen = getActiveQueue().size();
      const avgWait = state.waitSamples.length > 0
        ? state.waitSamples.reduce((a, b) => a + b, 0) / state.waitSamples.length
        : 0;
      const totalServerCapacityTime = state.simTime * state.driverCount;
      const utilPct = totalServerCapacityTime > 0
        ? Math.min(100, (state.totalBusyTime / totalServerCapacityTime) * 100)
        : 0;

      dom.simClock.textContent = formatClock(state.simTime);
      dom.statQueueLen.textContent = String(qLen);
      dom.statAvgWait.textContent = `${avgWait.toFixed(1)}s`;
      dom.statMaxWait.textContent = `${state.maxWaitSec.toFixed(1)}s`;
      dom.statServed.textContent = String(state.servedCount);
      dom.statUtil.textContent = `${utilPct.toFixed(0)}%`;
      dom.statReneged.textContent = String(state.renegedCount);
      dom.bannerPolicyLabel.textContent = state.mode;
      dom.bannerServerCount.textContent = `${state.driverCount} ${state.driverCount === 1 ? 'Unit' : 'Units'}`;
    }

    function renderQueue() {
      const riders = getActiveQueue().toArray();
      dom.queuePolicyBadge.textContent = state.mode === 'PRIORITY' ? 'PRIORITY ORDER' : 'FIFO ORDER';
      dom.queueCountBadge.textContent = `${riders.length} IN QUEUE`;

      if (riders.length === 0) {
        dom.queueTrack.innerHTML = `
          <div class="empty-state">
            <span>No riders currently waiting in the pickup queue.</span>
            <code>${state.running ? 'Awaiting next stochastic arrival...' : 'Simulation paused or ready to start'}</code>
          </div>
        `;
        return;
      }

      const frag = document.createDocumentFragment();
      riders.forEach((rider, index) => {
        const isHead = index === 0;
        const waited = Math.max(0, state.simTime - rider.arrivalTime);
        const remainingPatience = Math.max(0, rider.patienceLimit - waited);
        const pctLeft = Math.max(0, Math.min(100, (remainingPatience / rider.patienceLimit) * 100));

        let fillClass = '';
        if (pctLeft <= 25) fillClass = 'critical';
        else if (pctLeft <= 55) fillClass = 'warn';

        const isPriority = rider.tierKey !== 'STANDARD';
        const tierClass = rider.tierKey === 'PREMIUM'
          ? 'premium'
          : rider.tierKey === 'ACCESSIBILITY'
            ? 'access'
            : '';

        const card = document.createElement('article');
        card.className = `rider-card${isHead ? ' next-up' : ''}${isPriority ? ' priority-high' : ''}`;
        card.innerHTML = `
          <div class="rider-top">
            <div class="rider-identity">
              <div class="monogram${isPriority ? ' priority' : ''}">${rider.initials}</div>
              <div class="rider-name-group">
                <div class="rider-name">${rider.name}</div>
                <div class="rider-id">${rider.id} · Wait ${waited.toFixed(1)}s</div>
              </div>
            </div>
            ${isHead ? '<span class="head-pill">HEAD</span>' : ''}
          </div>

          <div class="rider-meta">
            <div class="rider-zone">Pickup: <strong>${rider.zone}</strong></div>
            <span class="tier-tag ${tierClass}">${rider.tierLabel}</span>
          </div>

          <div class="patience-wrap">
            <div class="patience-row">
              <span>Patience</span>
              <span>${remainingPatience.toFixed(1)}s left</span>
            </div>
            <div class="patience-bar">
              <div class="patience-fill ${fillClass}" style="width: ${pctLeft.toFixed(1)}%"></div>
            </div>
          </div>
        `;
        frag.appendChild(card);
      });

      dom.queueTrack.innerHTML = '';
      dom.queueTrack.appendChild(frag);
    }

    function renderDrivers() {
      let busyCount = 0;
      for (const d of state.drivers) {
        if (d.busy) busyCount += 1;
      }
      const idleCount = state.drivers.length - busyCount;
      dom.fleetSummaryBadge.textContent = `${idleCount} IDLE / ${busyCount} BUSY`;

      const frag = document.createDocumentFragment();
      for (const d of state.drivers) {
        const card = document.createElement('div');
        card.className = `driver-card${d.busy ? ' busy' : ''}`;

        let detailHtml = '';
        let progressPct = 0;

        if (d.busy && d.rider) {
          const elapsed = Math.max(0, d.tripDuration - d.remainingTime);
          progressPct = d.tripDuration > 0 ? Math.min(100, (elapsed / d.tripDuration) * 100) : 0;
          detailHtml = `
            <div class="driver-rider-line">${d.rider.name} (${d.rider.id})</div>
            <div class="driver-eta-line">Drop-off ETA: ${Math.max(0, d.remainingTime).toFixed(1)}s · ${d.rider.zone}</div>
          `;
        } else {
          detailHtml = `
            <div class="driver-rider-line">Standing by at zone</div>
            <div class="driver-eta-line">Ready for immediate dispatch</div>
          `;
        }

        card.innerHTML = `
          <div class="driver-top">
            <div class="driver-unit-info">
              <div class="cab-icon-box">${renderCabMiniSvg(d.busy)}</div>
              <div>
                <div class="driver-unit-id">${d.unitCode}</div>
                <div class="driver-medallion">${d.medallion}</div>
              </div>
            </div>
            <span class="state-badge">${d.busy ? 'BUSY' : 'IDLE'}</span>
          </div>
          <div class="driver-detail">${detailHtml}</div>
          <div class="trip-progress-track">
            <div class="trip-progress-fill" style="width: ${progressPct.toFixed(1)}%"></div>
          </div>
        `;
        frag.appendChild(card);
      }

      dom.driversGrid.innerHTML = '';
      dom.driversGrid.appendChild(frag);
    }

    function renderChart() {
      const canvas = dom.chartCanvas;
      const dpr = window.devicePixelRatio || 1;
      const rect = canvas.getBoundingClientRect();
      if (rect.width === 0 || rect.height === 0) return;

      const targetW = Math.round(rect.width * dpr);
      const targetH = Math.round(rect.height * dpr);
      if (canvas.width !== targetW || canvas.height !== targetH) {
        canvas.width = targetW;
        canvas.height = targetH;
      }

      const ctx = canvas.getContext('2d');
      ctx.save();
      ctx.scale(dpr, dpr);

      const w = rect.width;
      const h = rect.height;
      const pad = { top: 16, right: 16, bottom: 26, left: 36 };
      const plotW = Math.max(10, w - pad.left - pad.right);
      const plotH = Math.max(10, h - pad.top - pad.bottom);

      ctx.clearRect(0, 0, w, h);

      const windowSec = 60;
      const maxT = Math.max(windowSec, state.simTime);
      const minT = maxT - windowSec;

      const visiblePts = state.history.filter((pt) => pt.t >= minT);
      if (visiblePts.length === 0) {
        visiblePts.push({ t: minT, q: 0 });
      }

      let maxQ = 5;
      for (const pt of visiblePts) {
        if (pt.q > maxQ) maxQ = pt.q;
      }
      maxQ = Math.ceil(maxQ * 1.2);

      ctx.font = '10px ui-monospace, SFMono-Regular, Menlo, monospace';
      ctx.textAlign = 'right';
      ctx.textBaseline = 'middle';

      const gridRows = 4;
      for (let i = 0; i <= gridRows; i++) {
        const frac = i / gridRows;
        const y = pad.top + plotH - frac * plotH;
        const val = Math.round(frac * maxQ);

        ctx.strokeStyle = i === 0 ? '#cbd5e1' : '#e2e8f0';
        ctx.lineWidth = 1;
        ctx.beginPath();
        ctx.moveTo(pad.left, y);
        ctx.lineTo(pad.left + plotW, y);
        ctx.stroke();

        ctx.fillStyle = '#64748b';
        ctx.fillText(String(val), pad.left - 8, y);
      }

      ctx.textAlign = 'center';
      ctx.textBaseline = 'top';
      ctx.fillStyle = '#64748b';
      ctx.fillText(`-${windowSec}s`, pad.left, pad.top + plotH + 7);
      ctx.fillText(`-${Math.round(windowSec / 2)}s`, pad.left + plotW / 2, pad.top + plotH + 7);
      ctx.fillText('NOW', pad.left + plotW, pad.top + plotH + 7);

      const coords = visiblePts.map((pt) => {
        const xNorm = (pt.t - minT) / windowSec;
        const yNorm = Math.min(1, pt.q / maxQ);
        return {
          x: pad.left + Math.max(0, Math.min(1, xNorm)) * plotW,
          y: pad.top + plotH - yNorm * plotH
        };
      });

      const currentQ = getActiveQueue().size();
      const currentY = pad.top + plotH - Math.min(1, currentQ / maxQ) * plotH;
      coords.push({ x: pad.left + plotW, y: currentY });

      if (coords.length > 1) {
        const grad = ctx.createLinearGradient(0, pad.top, 0, pad.top + plotH);
        grad.addColorStop(0, 'rgba(217, 119, 6, 0.18)');
        grad.addColorStop(1, 'rgba(217, 119, 6, 0.0)');

        ctx.beginPath();
        ctx.moveTo(coords[0].x, pad.top + plotH);
        for (const c of coords) ctx.lineTo(c.x, c.y);
        ctx.lineTo(coords[coords.length - 1].x, pad.top + plotH);
        ctx.closePath();
        ctx.fillStyle = grad;
        ctx.fill();

        ctx.beginPath();
        ctx.moveTo(coords[0].x, coords[0].y);
        for (let i = 1; i < coords.length; i++) {
          ctx.lineTo(coords[i].x, coords[i].y);
        }
        ctx.strokeStyle = '#d97706';
        ctx.lineWidth = 2;
        ctx.lineJoin = 'round';
        ctx.stroke();
      }

      ctx.restore();

      dom.chartPeakBadge.textContent = `PEAK: ${state.peakQueueLen}`;
      dom.chartCurrentReadout.textContent = `Current: ${currentQ} riders`;
    }

    function renderLogs() {
      dom.logCountBadge.textContent = `${state.logs.length} EVENTS`;
      if (state.logs.length === 0) return;

      dom.eventLog.innerHTML = state.logs
        .map(
          (entry) => `
          <div class="log-row">
            <span class="log-time">${entry.time}</span>
            <span class="log-tag ${entry.tagType}">${entry.tagLabel}</span>
            <span>${entry.message}</span>
          </div>
        `
        )
        .join('');
    }

    function renderTransportStatus() {
      dom.btnStart.disabled = state.running;
      dom.btnPause.disabled = !state.running;

      if (state.running) {
        dom.simStatusDot.classList.remove('paused');
        dom.simStatusText.textContent = `ACTIVE · ${state.speed}x`;
      } else {
        dom.simStatusDot.classList.add('paused');
        dom.simStatusText.textContent = state.simTime > 0 ? 'PAUSED' : 'STANDBY';
      }
    }

    function renderAll() {
      renderTransportStatus();
      renderKPIs();
      renderQueue();
      renderDrivers();
      renderChart();
      renderLogs();
    }

    function resizeDriverFleet(newCount) {
      const clamped = Math.max(1, Math.min(10, newCount));
      state.driverCount = clamped;
      dom.driversVal.textContent = String(clamped);

      if (state.drivers.length < clamped) {
        for (let i = state.drivers.length + 1; i <= clamped; i++) {
          state.drivers.push({
            id: i,
            unitCode: `UNIT-${String(i).padStart(2, '0')}`,
            medallion: `NYC-${8400 + i * 37}`,
            busy: false,
            rider: null,
            tripDuration: 0,
            remainingTime: 0
          });
        }
      } else if (state.drivers.length > clamped) {
        while (state.drivers.length > clamped) {
          const idleIdx = state.drivers.map((d) => d.busy).lastIndexOf(false);
          if (idleIdx !== -1) state.drivers.splice(idleIdx, 1);
          else state.drivers.pop();
        }
      }

      dispatchAvailableDrivers();
      renderAll();
    }

    function resetSimulation() {
      state.running = false;
      state.simTime = 0;
      state.nextRequestNum = 1;
      state.nextArrivalIn = sampleNextArrivalInterval();
      state.fifoQueue.clear();
      state.priorityQueue.clear();
      state.drivers = createDriverPool(state.driverCount);
      state.waitSamples = [];
      state.maxWaitSec = 0;
      state.servedCount = 0;
      state.renegedCount = 0;
      state.totalBusyTime = 0;
      state.history = [{ t: 0, q: 0 }];
      state.peakQueueLen = 0;
      state.lastHistorySampleTime = 0;
      state.logs = [];

      addLog('system', 'RESET', 'Simulation state cleared and fleet reset to standby.');
      renderAll();
    }

    function bindEvents() {
      dom.btnStart.addEventListener('click', () => {
        if (!state.running) {
          state.running = true;
          lastFrameTime = performance.now();
          addLog('system', 'START', `Dispatch engine started at ${state.speed}x speed.`);
          renderTransportStatus();
        }
      });

      dom.btnPause.addEventListener('click', () => {
        if (state.running) {
          state.running = false;
          addLog('system', 'PAUSE', 'Dispatch engine paused.');
          renderAll();
        }
      });

      dom.btnReset.addEventListener('click', () => {
        resetSimulation();
      });

      dom.modeFifo.addEventListener('click', () => {
        dom.modeFifo.classList.add('active');
        dom.modePriority.classList.remove('active');
        syncQueuesOnModeSwitch('FIFO');
      });

      dom.modePriority.addEventListener('click', () => {
        dom.modePriority.classList.add('active');
        dom.modeFifo.classList.remove('active');
        syncQueuesOnModeSwitch('PRIORITY');
      });

      dom.speedBtns.forEach((btn) => {
        btn.addEventListener('click', () => {
          const spd = Number(btn.dataset.speed);
          state.speed = spd;
          dom.speedBtns.forEach((b) => b.classList.toggle('active', b === btn));
          dom.speedBtns.forEach((b) => b.classList.toggle('amber', b === btn));
          renderTransportStatus();
        });
      });

      dom.arrivalSlider.addEventListener('input', (e) => {
        state.arrivalRatePerMin = Number(e.target.value);
        dom.arrivalVal.textContent = `${state.arrivalRatePerMin} / min`;
      });

      dom.driversSlider.addEventListener('input', (e) => {
        resizeDriverFleet(Number(e.target.value));
      });

      dom.minRideSlider.addEventListener('input', (e) => {
        state.minRideSec = Number(e.target.value);
        if (state.maxRideSec < state.minRideSec) {
          state.maxRideSec = state.minRideSec;
          dom.maxRideSlider.value = String(state.maxRideSec);
          dom.maxRideVal.textContent = `${state.maxRideSec.toFixed(1)}s`;
        }
        dom.minRideVal.textContent = `${state.minRideSec.toFixed(1)}s`;
      });

      dom.maxRideSlider.addEventListener('input', (e) => {
        state.maxRideSec = Number(e.target.value);
        if (state.minRideSec > state.maxRideSec) {
          state.minRideSec = state.maxRideSec;
          dom.minRideSlider.value = String(state.minRideSec);
          dom.minRideVal.textContent = `${state.minRideSec.toFixed(1)}s`;
        }
        dom.maxRideVal.textContent = `${state.maxRideSec.toFixed(1)}s`;
      });

      dom.patienceSlider.addEventListener('input', (e) => {
        state.patienceSec = Number(e.target.value);
        dom.patienceVal.textContent = `${state.patienceSec.toFixed(1)}s`;
      });

      window.addEventListener('resize', () => {
        renderChart();
      });
    }

    let lastFrameTime = performance.now();
    let uiSyncAccumulator = 0;

    function loop(now) {
      const rawDt = Math.min(0.1, Math.max(0, (now - lastFrameTime) / 1000));
      lastFrameTime = now;

      if (state.running) {
        const simDt = rawDt * state.speed;
        const subSteps = Math.max(1, Math.ceil(simDt / 0.05));
        const stepSize = simDt / subSteps;
        for (let i = 0; i < subSteps; i++) {
          stepSimulation(stepSize);
        }

        uiSyncAccumulator += rawDt;
        if (uiSyncAccumulator >= 0.08) {
          uiSyncAccumulator = 0;
          renderAll();
        }
      }

      requestAnimationFrame(loop);
    }

    bindEvents();
    resetSimulation();
    requestAnimationFrame(loop);
  </script>
</body>
</html>
