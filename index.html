import React, { useState, useEffect, useRef } from 'react';
import {
  BarChart3,
  Shield,
  Calculator,
  Brain,
  Landmark,
  Building2,
  ArrowUpRight,
  ArrowDown,
  GraduationCap,
  Sparkles,
  BookOpen,
  Compass,
} from 'lucide-react';

// Exact subject catalog with verified URLs, Arabic names, icons, and descriptions
const SUBJECTS = [
  {
    id: 'statistical-analysis',
    title: 'Statistical Analysis',
    arabicTitle: 'تحليل إحصائي',
    url: 'https://dodapro.github.io/Statistical-analysis/',
    icon: BarChart3,
    description:
      'Master data distributions, hypothesis testing, and regression models.',
    accent: 'from-[#C5A15B]/20 to-[#073D32]/20',
  },
  {
    id: 'sports-insurance',
    title: 'Sports & Insurance',
    arabicTitle: 'رياضة وتأمين',
    url: 'https://dodapro.github.io/sports-insurance-final-bank/',
    icon: Shield,
    description:
      'Practice actuarial math, risk assessment, and insurance principles.',
    accent: 'from-[#C5A15B]/20 to-[#092B25]/25',
  },
  {
    id: 'tax-accounting',
    title: 'Tax Accounting',
    arabicTitle: 'محاسبة ضريبية',
    url: 'https://dodapro.github.io/tax-accounting-final-bank/',
    icon: Calculator,
    description:
      'Review tax laws, income calculations, and compliance frameworks.',
    accent: 'from-[#C5A15B]/20 to-[#073D32]/20',
  },
  {
    id: 'dss',
    title: 'Decision Support Systems',
    arabicTitle: 'نظم دعم واتخاذ القرار',
    url: 'https://dodapro.github.io/dss-final-bank/',
    icon: Brain,
    description:
      'Explore analytical modeling, BI tools, and strategic decision systems.',
    accent: 'from-[#C5A15B]/20 to-[#092B25]/25',
  },
  {
    id: 'fin-inst',
    title: 'Financial Institutions Management & Finance',
    arabicTitle: 'إدارة مؤسسات مالية وتمويل',
    url: 'https://dodapro.github.io/fin-inst-final-bank/',
    icon: Landmark,
    description:
      'Study banking operations, capital markets, and financial risk management.',
    accent: 'from-[#C5A15B]/20 to-[#073D32]/20',
  },
  {
    id: 'public-administration',
    title: 'Public Administration',
    arabicTitle: 'إدارة عامة',
    url: 'https://dodapro.github.io/pa-final-bank/',
    icon: Building2,
    description:
      'Cover public policy, governance structures, and administrative theory.',
    accent: 'from-[#C5A15B]/20 to-[#092B25]/25',
  },
];

// Custom hook for smooth count-up animation when element enters viewport
function useCountUp(target, duration = 1200, startWhenVisible = true) {
  const [count, setCount] = useState(0);
  const ref = useRef(null);
  const hasAnimated = useRef(false);

  useEffect(() => {
    const node = ref.current;
    if (!node) return;

    const runAnimation = () => {
      if (hasAnimated.current) return;
      hasAnimated.current = true;
      const startTime = performance.now();

      const tick = (now) => {
        const progress = Math.min((now - startTime) / duration, 1);
        // Ease-out cubic for polished deceleration
        const eased = 1 - Math.pow(1 - progress, 3);
        setCount(Math.round(eased * target));
        if (progress < 1) {
          requestAnimationFrame(tick);
        }
      };
      requestAnimationFrame(tick);
    };

    if (!startWhenVisible) {
      runAnimation();
      return;
    }

    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0].isIntersecting) {
          runAnimation();
          observer.disconnect();
        }
      },
      { threshold: 0.3 }
    );

    observer.observe(node);
    return () => observer.disconnect();
  }, [target, duration, startWhenVisible]);

  return { count, ref };
}

// Live temporal-spatial coordinate state ("نسيج الزماكان · SPACETIME FABRIC")
function useSpacetimeCoordinates() {
  const [coords, setCoords] = useState(() => {
    const now = new Date();
    return {
      timeLabel: now.toLocaleTimeString([], {
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit',
      }),
      phase: now.getHours() >= 6 && now.getHours() < 18 ? 'SOLAR ARC' : 'SIDEREAL ARC',
      deltaT: 'Δt +00.00s',
      deltaR: 'Δr 00°00′',
    };
  });

  useEffect(() => {
    const updateClock = () => {
      const now = new Date();
      const hours = now.getHours();
      const minutes = now.getMinutes();
      const seconds = now.getSeconds();
      // Derive subtle harmonic coordinate offsets from current time
      const driftSec = ((hours * 3600 + minutes * 60 + seconds) % 600) / 10;
      const latDeg = 24 + ((hours * 3 + Math.floor(minutes / 15)) % 18);
      const latMin = (minutes + seconds) % 60;

      setCoords({
        timeLabel: now.toLocaleTimeString([], {
          hour: '2-digit',
          minute: '2-digit',
          second: '2-digit',
        }),
        phase: hours >= 6 && hours < 18 ? 'SOLAR ARC' : 'SIDEREAL ARC',
        deltaT: `Δt +${driftSec.toFixed(2)}s`,
        deltaR: `Δr ${String(latDeg).padStart(2, '0')}°${String(latMin).padStart(2, '0')}′`,
      });
    };

    updateClock();
    const timer = window.setInterval(updateClock, 1000);
    return () => window.clearInterval(timer);
  }, []);

  return coords;
}

// Continuous Spacetime Fabric ("نسيج الزماكان") canvas with astrolabe rings,
// meridian/latitude coordinate weave, and smooth cursor-lerp warp
function SpacetimeFabricCanvas() {
  const canvasRef = useRef(null);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    if (!ctx) return;

    const prefersReducedMotion =
      window.matchMedia &&
      window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    let width = 0;
    let height = 0;
    let dpr = Math.min(window.devicePixelRatio || 1, 2);
    let animationFrameId = null;

    // Target and smoothed pointer state (normalized -1..1 + screen coordinates)
    const pointer = {
      targetX: 0.5,
      targetY: 0.35,
      currentX: 0.5,
      currentY: 0.35,
      active: false,
    };

    const resize = () => {
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      width = window.innerWidth;
      height = window.innerHeight;
      canvas.width = Math.floor(width * dpr);
      canvas.height = Math.floor(height * dpr);
      canvas.style.width = `${width}px`;
      canvas.style.height = `${height}px`;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    };

    const handlePointerMove = (e) => {
      if (prefersReducedMotion) return;
      const clientX =
        e.touches && e.touches.length > 0 ? e.touches[0].clientX : e.clientX;
      const clientY =
        e.touches && e.touches.length > 0 ? e.touches[0].clientY : e.clientY;
      if (typeof clientX === 'number' && typeof clientY === 'number') {
        pointer.targetX = Math.max(0, Math.min(1, clientX / Math.max(width, 1)));
        pointer.targetY = Math.max(0, Math.min(1, clientY / Math.max(height, 1)));
        pointer.active = true;
      }
    };

    const handlePointerLeave = () => {
      pointer.targetX = 0.5;
      pointer.targetY = 0.35;
      pointer.active = false;
    };

    resize();
    window.addEventListener('resize', resize, { passive: true });
    window.addEventListener('pointermove', handlePointerMove, { passive: true });
    window.addEventListener('touchmove', handlePointerMove, { passive: true });
    window.addEventListener('pointerleave', handlePointerLeave, { passive: true });

    // Compute warped point in the spacetime coordinate weave
    const warpPoint = (x, y, px, py, timeSec) => {
      if (prefersReducedMotion) {
        return { x, y, influence: 0 };
      }
      const dx = x - px;
      const dy = y - py;
      const distSq = dx * dx + dy * dy;
      const radius = Math.min(width, height) * 0.34;
      const radiusSq = radius * radius;
      const influence = Math.max(0, 1 - distSq / radiusSq);
      const smoothInfluence = influence * influence * (3 - 2 * influence);

      // Gentle gravitational/astrolabe pull + subtle temporal wave
      const waveX = Math.sin(y * 0.008 + timeSec * 0.45) * 4.5;
      const waveY = Math.cos(x * 0.008 + timeSec * 0.38) * 4.5;
      const pullStrength = 18 * smoothInfluence;

      return {
        x: x + waveX - (dx / (Math.sqrt(distSq) + 1)) * pullStrength,
        y: y + waveY - (dy / (Math.sqrt(distSq) + 1)) * pullStrength,
        influence: smoothInfluence,
      };
    };

    const render = (nowMs) => {
      const timeSec = prefersReducedMotion ? 0 : nowMs * 0.001;

      // Smooth lerp toward target cursor
      const lerpFactor = prefersReducedMotion ? 1 : 0.065;
      pointer.currentX += (pointer.targetX - pointer.currentX) * lerpFactor;
      pointer.currentY += (pointer.targetY - pointer.currentY) * lerpFactor;

      const px = pointer.currentX * width;
      const py = pointer.currentY * height;

      ctx.clearRect(0, 0, width, height);

      // 1. Subtle Celestial & Astrolabe Orbital Rings centered near upper-mid field
      const centerX = width * 0.5 + (pointer.currentX - 0.5) * 26;
      const centerY = Math.min(height * 0.34, 340) + (pointer.currentY - 0.5) * 18;
      const baseRadius = Math.min(width, height) * 0.34;

      const rings = [
        { r: baseRadius * 0.52, dash: [4, 10], rot: timeSec * 0.04, alpha: 0.14 },
        { r: baseRadius * 0.82, dash: [2, 8], rot: -timeSec * 0.028, alpha: 0.12 },
        { r: baseRadius * 1.14, dash: [], rot: timeSec * 0.016, alpha: 0.09 },
      ];

      rings.forEach((ring, idx) => {
        ctx.save();
        ctx.translate(centerX, centerY);
        ctx.rotate(ring.rot);
        ctx.beginPath();
        ctx.arc(0, 0, ring.r, 0, Math.PI * 2);
        ctx.strokeStyle =
          idx === 1
            ? `rgba(154, 174, 159, ${ring.alpha})`
            : `rgba(197, 161, 91, ${ring.alpha})`;
        ctx.lineWidth = 1;
        if (ring.dash.length > 0) {
          ctx.setLineDash(ring.dash);
        }
        ctx.stroke();

        // Cardinal astrolabe tick marks on outer/middle rings
        for (let t = 0; t < 12; t++) {
          const angle = (t * Math.PI) / 6;
          const innerR = ring.r - (t % 3 === 0 ? 7 : 3.5);
          const outerR = ring.r + (t % 3 === 0 ? 4 : 1.5);
          ctx.beginPath();
          ctx.moveTo(Math.cos(angle) * innerR, Math.sin(angle) * innerR);
          ctx.lineTo(Math.cos(angle) * outerR, Math.sin(angle) * outerR);
          ctx.strokeStyle = `rgba(197, 161, 91, ${ring.alpha * 1.35})`;
          ctx.setLineDash([]);
          ctx.stroke();
        }
        ctx.restore();
      });

      // 2. Spacetime Coordinate Meridian & Latitude Mesh
      const spacing = width < 640 ? 72 : width < 1024 ? 84 : 96;
      const stepSub = 24;
      const cols = Math.ceil(width / spacing) + 1;
      const rows = Math.ceil(height / spacing) + 1;

      // Vertical meridian lines
      for (let c = 0; c <= cols; c++) {
        const baseX = c * spacing;
        const isMajor = c % 2 === 0;
        ctx.beginPath();
        let maxLocalInfluence = 0;

        for (let y = 0; y <= height + stepSub; y += stepSub) {
          const pt = warpPoint(baseX, y, px, py, timeSec);
          if (pt.influence > maxLocalInfluence) {
            maxLocalInfluence = pt.influence;
          }
          if (y === 0) {
            ctx.moveTo(pt.x, pt.y);
          } else {
            ctx.lineTo(pt.x, pt.y);
          }
        }

        const baseAlpha = isMajor ? 0.11 : 0.055;
        const boostAlpha = maxLocalInfluence * 0.18;
        ctx.strokeStyle = isMajor
          ? `rgba(197, 161, 91, ${baseAlpha + boostAlpha})`
          : `rgba(154, 174, 159, ${baseAlpha + boostAlpha * 0.7})`;
        ctx.lineWidth = isMajor ? 1 : 0.75;
        ctx.stroke();
      }

      // Horizontal latitude lines
      for (let r = 0; r <= rows; r++) {
        const baseY = r * spacing;
        const isMajor = r % 2 === 0;
        ctx.beginPath();
        let maxLocalInfluence = 0;

        for (let x = 0; x <= width + stepSub; x += stepSub) {
          const pt = warpPoint(x, baseY, px, py, timeSec);
          if (pt.influence > maxLocalInfluence) {
            maxLocalInfluence = pt.influence;
          }
          if (x === 0) {
            ctx.moveTo(pt.x, pt.y);
          } else {
            ctx.lineTo(pt.x, pt.y);
          }
        }

        const baseAlpha = isMajor ? 0.1 : 0.05;
        const boostAlpha = maxLocalInfluence * 0.18;
        ctx.strokeStyle = isMajor
          ? `rgba(197, 161, 91, ${baseAlpha + boostAlpha})`
          : `rgba(154, 174, 159, ${baseAlpha + boostAlpha * 0.7})`;
        ctx.lineWidth = isMajor ? 1 : 0.75;
        ctx.stroke();
      }

      // 3. Coordinate Intersection Nodes (Astrolabe Crosshairs)
      for (let c = 0; c <= cols; c++) {
        for (let r = 0; r <= rows; r++) {
          const pt = warpPoint(c * spacing, r * spacing, px, py, timeSec);
          const nodeAlpha = 0.16 + pt.influence * 0.55;
          const dotRadius = 1.15 + pt.influence * 1.4;

          ctx.beginPath();
          ctx.arc(pt.x, pt.y, dotRadius, 0, Math.PI * 2);
          ctx.fillStyle = `rgba(197, 161, 91, ${nodeAlpha})`;
          ctx.fill();

          if (pt.influence > 0.18) {
            ctx.beginPath();
            ctx.arc(pt.x, pt.y, dotRadius + 4.5, 0, Math.PI * 2);
            ctx.strokeStyle = `rgba(197, 161, 91, ${pt.influence * 0.28})`;
            ctx.lineWidth = 0.8;
            ctx.stroke();
          }
        }
      }

      if (!prefersReducedMotion) {
        animationFrameId = window.requestAnimationFrame(render);
      }
    };

    animationFrameId = window.requestAnimationFrame(render);

    return () => {
      window.removeEventListener('resize', resize);
      window.removeEventListener('pointermove', handlePointerMove);
      window.removeEventListener('touchmove', handlePointerMove);
      window.removeEventListener('pointerleave', handlePointerLeave);
      if (animationFrameId) {
        window.cancelAnimationFrame(animationFrameId);
      }
    };
  }, []);

  return (
    <canvas
      ref={canvasRef}
      aria-hidden="true"
      className="pointer-events-none fixed inset-0 z-0 h-full w-full opacity-90"
    />
  );
}

// Compact temporal-spatial coordinate readout pill ("نسيج الزماكان · SPACETIME FABRIC")
function SpacetimeCoordinateBadge({ className = '' }) {
  const { timeLabel, phase, deltaT, deltaR } = useSpacetimeCoordinates();

  return (
    <div
      aria-label="ZAMAKAN · COORDINATE FABRIC live coordinates"
      className={`inline-flex flex-wrap items-center justify-center gap-x-2.5 gap-y-1 rounded-full border border-[#C5A15B]/30 bg-[#092B25]/85 px-3.5 py-1.5 text-[11px] backdrop-blur-md shadow-inner shadow-[#C5A15B]/10 ${className}`}
    >
      <span className="flex items-center gap-1.5 font-semibold tracking-wider text-[#C5A15B]">
        <Compass className="h-3.5 w-3.5 text-[#C5A15B]" />
        <span dir="rtl" className="font-arabic text-xs font-bold text-[#F4F0E6]">
          نسيج الزماكان
        </span>
        <span className="text-[#C5A15B]/50">·</span>
        <span className="tracking-[0.14em] text-[#E9E2D2]">ZAMAKAN · COORDINATE FABRIC</span>
      </span>

      <span className="hidden text-[#C5A15B]/35 sm:inline">|</span>

      <span className="font-mono text-[10px] font-medium tracking-wider text-[#9AAE9F] tabular-nums">
        {timeLabel}
      </span>

      <span className="hidden text-[#C5A15B]/35 md:inline">·</span>

      <span className="hidden font-mono text-[10px] font-semibold tracking-wider text-[#C5A15B]/90 tabular-nums md:inline">
        {deltaT} · {deltaR}
      </span>

      <span className="rounded-full border border-[#C5A15B]/25 bg-[#073D32]/90 px-2 py-0.5 text-[9px] font-bold tracking-[0.14em] text-[#9AAE9F]">
        {phase}
      </span>
    </div>
  );
}

// Top minimal sticky navigation bar in Deep Emerald & Antique Gold
function Navbar({ onExplore }) {
  return (
    <header className="sticky top-0 z-40 w-full border-b border-[#C5A15B]/20 bg-[#092B25]/85 backdrop-blur-xl">
      <div className="mx-auto flex max-w-7xl items-center justify-between gap-3 px-4 py-3.5 sm:px-6 lg:px-8">
        <div className="flex min-w-0 items-center gap-3 sm:gap-4">
          <a
            href="#top"
            aria-label="FULK | فُلْك — Return to top"
            className="group inline-flex shrink-0 items-baseline gap-2 rounded-lg border border-[#C5A15B]/35 bg-[#073D32]/85 px-3 py-1.5 transition-all duration-300 hover:border-[#C5A15B] hover:bg-[#073D32] focus:outline-none focus-visible:ring-2 focus-visible:ring-[#C5A15B]"
          >
            <span className="font-display text-xs font-extrabold tracking-[0.22em] text-[#C5A15B] transition-colors group-hover:text-[#F4F0E6] sm:text-sm">
              FULK
            </span>
            <span aria-hidden="true" className="text-[#C5A15B]/45">
              |
            </span>
            <span
              dir="rtl"
              lang="ar"
              className="font-arabic text-xs font-bold text-[#F4F0E6] transition-colors group-hover:text-[#C5A15B] sm:text-sm"
            >
              فُلْك
            </span>
          </a>

          <span aria-hidden="true" className="h-5 w-px shrink-0 bg-[#C5A15B]/25" />

          <a
            href="#top"
            className="group flex min-w-0 items-center gap-2.5 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-[#C5A15B]"
          >
            <div className="hidden h-9 w-9 shrink-0 items-center justify-center rounded-xl border border-[#C5A15B]/35 bg-gradient-to-br from-[#073D32] to-[#092B25] text-[#C5A15B] shadow-md shadow-black/25 transition-all duration-300 group-hover:border-[#C5A15B] group-hover:text-[#F4F0E6] sm:flex">
              <GraduationCap className="h-4 w-4" />
            </div>
            <div className="flex min-w-0 flex-col">
              <span className="font-display truncate text-xs font-bold tracking-wider text-[#F4F0E6] sm:text-sm md:text-base">
                FINAL EXAM HUB
              </span>
              <span className="hidden text-[11px] font-medium tracking-wide text-[#9AAE9F] md:block">
                Central Academic Portal
              </span>
            </div>
          </a>
        </div>

        <div className="hidden xl:flex">
          <SpacetimeCoordinateBadge />
        </div>

        <a
          href="#subjects"
          onClick={(e) => {
            e.preventDefault();
            onExplore();
          }}
          className="inline-flex shrink-0 items-center gap-2 rounded-full border border-[#C5A15B]/35 bg-[#073D32]/80 px-4 py-2 text-xs font-semibold tracking-[0.14em] text-[#E9E2D2] transition-all duration-300 hover:border-[#C5A15B] hover:bg-[#C5A15B] hover:text-[#092B25] hover:shadow-lg hover:shadow-[#C5A15B]/15 focus:outline-none focus-visible:ring-2 focus-visible:ring-[#C5A15B] sm:text-sm"
        >
          <BookOpen className="h-4 w-4" />
          <span>SUBJECTS</span>
        </a>
      </div>
    </header>
  );
}

// Hero section with FULK sponsorship label and soft emerald/gold academic backdrop
function Hero({ onExplore }) {
  return (
    <section
      id="top"
      className="relative overflow-hidden px-4 pb-16 pt-16 sm:px-6 sm:pb-24 sm:pt-24 lg:px-8"
    >
      {/* Ambient Radial Glows */}
      <div
        aria-hidden="true"
        className="pointer-events-none absolute inset-0 overflow-hidden"
      >
        <div className="ambient-glow absolute left-1/2 top-0 h-[430px] w-[740px] -translate-x-1/2 -translate-y-1/4 rounded-full bg-[#073D32]/85 blur-[110px]" />
        <div className="ambient-gold absolute left-1/2 top-16 h-[240px] w-[460px] -translate-x-1/2 rounded-full bg-[#C5A15B]/12 blur-[100px]" />
        <div className="ambient-float-a absolute left-[10%] top-[28%] h-44 w-44 rounded-full bg-[#C5A15B]/10 blur-[85px]" />
        <div className="ambient-float-b absolute right-[10%] top-[40%] h-52 w-52 rounded-full bg-[#073D32]/75 blur-[90px]" />
      </div>

      <div className="relative mx-auto max-w-4xl text-center">
        {/* Status Badge */}
        <div className="mb-4 inline-flex items-center gap-2.5 rounded-full border border-[#C5A15B]/30 bg-[#092B25]/85 px-4 py-1.5 backdrop-blur-md shadow-inner shadow-[#C5A15B]/10">
          <span className="relative flex h-2.5 w-2.5">
            <span className="status-ping absolute inline-flex h-full w-full rounded-full bg-[#C5A15B] opacity-75" />
            <span className="relative inline-flex h-2.5 w-2.5 rounded-full bg-[#C5A15B]" />
          </span>
          <span className="text-[11px] font-bold tracking-[0.18em] text-[#E9E2D2] sm:text-xs">
            YOUR EXAM PREPARATION STARTS HERE
          </span>
        </div>

        {/* Tasteful Typographic FULK Sponsorship Signature */}
        <div className="mb-4 flex items-center justify-center gap-3">
          <span
            aria-hidden="true"
            className="h-px w-8 bg-gradient-to-r from-transparent to-[#C5A15B]/60 sm:w-12"
          />
          <span className="text-[11px] font-semibold tracking-[0.24em] text-[#C5A15B] sm:text-xs">
            AN INITIATIVE BY FULK
          </span>
          <span
            aria-hidden="true"
            className="h-px w-8 bg-gradient-to-l from-transparent to-[#C5A15B]/60 sm:w-12"
          />
        </div>

        {/* Spacetime Fabric Readout Pill (visible on mobile/tablet & hero centerpiece) */}
        <div className="mb-6 flex justify-center xl:hidden">
          <SpacetimeCoordinateBadge />
        </div>

        {/* Main Display Heading */}
        <h1 className="font-display bg-gradient-to-b from-[#F4F0E6] via-[#E9E2D2] to-[#C5A15B] bg-clip-text text-5xl font-extrabold tracking-tight text-transparent drop-shadow-[0_10px_30px_rgba(0,0,0,0.45)] sm:text-6xl lg:text-7xl">
          FINAL EXAM HUB
        </h1>

        {/* Subtitle */}
        <p className="mx-auto mt-6 max-w-2xl text-lg font-medium leading-relaxed text-[#E9E2D2] sm:text-xl lg:text-2xl">
          Everything you need to prepare for your finals, all in one place.
        </p>

        {/* Supporting Line */}
        <p className="mx-auto mt-3 max-w-xl text-sm font-medium tracking-wide text-[#9AAE9F] sm:text-base">
          Six subjects. Six question banks. One destination.
        </p>

        {/* Primary CTA */}
        <div className="mt-10 flex flex-col items-center justify-center gap-4 sm:flex-row">
          <button
            type="button"
            onClick={onExplore}
            className="group inline-flex items-center gap-3 rounded-xl border border-[#C5A15B]/60 bg-gradient-to-r from-[#C5A15B] to-[#B38E47] px-8 py-4 text-sm font-bold tracking-[0.12em] text-[#092B25] shadow-[0_14px_32px_-10px_rgba(197,161,91,0.45)] transition-all duration-300 hover:-translate-y-0.5 hover:from-[#D4B370] hover:to-[#C5A15B] hover:shadow-[0_18px_38px_-10px_rgba(197,161,91,0.6)] focus:outline-none focus-visible:ring-2 focus-visible:ring-[#C5A15B] focus-visible:ring-offset-2 focus-visible:ring-offset-[#073D32] sm:text-base"
          >
            <span>EXPLORE SUBJECTS</span>
            <ArrowDown className="h-4 w-4 transition-transform duration-300 group-hover:translate-y-1" />
          </button>
        </div>
      </div>
    </section>
  );
}

// Single animated stat item
function StatItem({ value, label, pad = 2 }) {
  const { count, ref } = useCountUp(value, 1100);
  const formatted = String(count).padStart(pad, '0');

  return (
    <div
      ref={ref}
      className="flex flex-col items-center justify-center px-6 py-5 text-center sm:py-6"
    >
      <span className="font-display bg-gradient-to-b from-[#F4F0E6] to-[#C5A15B] bg-clip-text text-4xl font-extrabold tracking-tight text-transparent tabular-nums sm:text-5xl">
        {formatted}
      </span>
      <span className="mt-1.5 text-[11px] font-bold tracking-[0.2em] text-[#9AAE9F] sm:text-xs">
        {label}
      </span>
    </div>
  );
}

// Compact glassmorphic stats strip
function StatsStrip() {
  return (
    <section
      aria-label="Portal Statistics"
      className="relative z-10 mx-auto max-w-5xl px-4 pb-12 sm:px-6 lg:px-8"
    >
      <div className="grid grid-cols-1 divide-y divide-[#C5A15B]/20 rounded-2xl border border-[#C5A15B]/25 bg-[#092B25]/80 shadow-2xl shadow-black/35 backdrop-blur-xl sm:grid-cols-3 sm:divide-x sm:divide-y-0">
        <StatItem value={6} label="SUBJECTS" />
        <StatItem value={6} label="QUESTION BANKS" />
        <StatItem value={1} label="CENTRAL HUB" />
      </div>
    </section>
  );
}

// Individual clickable subject card with hover elevation, gold border & RTL Arabic name
function SubjectCard({ subject, index }) {
  const Icon = subject.icon;

  return (
    <a
      href={subject.url}
      target="_blank"
      rel="noopener noreferrer"
      aria-label={`Open ${subject.title} (${subject.arabicTitle}) final exam question bank in a new tab`}
      className="group relative flex h-full flex-col overflow-hidden rounded-2xl border border-[#C5A15B]/20 bg-[#092B25]/90 p-6 shadow-xl shadow-black/30 backdrop-blur-md transition-all duration-300 ease-out hover:-translate-y-1.5 hover:border-[#C5A15B]/80 hover:bg-[#092B25] hover:shadow-[0_22px_45px_-16px_rgba(197,161,91,0.32)] focus:outline-none focus-visible:ring-2 focus-visible:ring-[#C5A15B] focus-visible:ring-offset-2 focus-visible:ring-offset-[#073D32] sm:p-7"
    >
      {/* Subtle Astrolabe / Coordinate Corner Hairlines */}
      <span
        aria-hidden="true"
        className="pointer-events-none absolute left-3 top-3 h-3 w-3 border-l border-t border-[#C5A15B]/30 transition-all duration-300 group-hover:h-4 group-hover:w-4 group-hover:border-[#C5A15B]"
      />
      <span
        aria-hidden="true"
        className="pointer-events-none absolute right-3 top-3 h-3 w-3 border-r border-t border-[#C5A15B]/30 transition-all duration-300 group-hover:h-4 group-hover:w-4 group-hover:border-[#C5A15B]"
      />
      <span
        aria-hidden="true"
        className="pointer-events-none absolute bottom-3 left-3 h-3 w-3 border-b border-l border-[#C5A15B]/20 transition-all duration-300 group-hover:h-4 group-hover:w-4 group-hover:border-[#C5A15B]/80"
      />
      <span
        aria-hidden="true"
        className="pointer-events-none absolute bottom-3 right-3 h-3 w-3 border-b border-r border-[#C5A15B]/20 transition-all duration-300 group-hover:h-4 group-hover:w-4 group-hover:border-[#C5A15B]/80"
      />

      {/* Subtle Hover Spotlight Gradient */}
      <div
        aria-hidden="true"
        className={`pointer-events-none absolute inset-0 bg-gradient-to-br ${subject.accent} opacity-0 transition-opacity duration-300 group-hover:opacity-100`}
      />

      {/* Top Row: Subject Icon & FINAL EXAM BANK Badge */}
      <div className="relative flex items-start justify-between gap-3">
        <div className="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl border border-[#C5A15B]/30 bg-[#073D32] text-[#C5A15B] shadow-md transition-all duration-300 group-hover:scale-105 group-hover:border-[#C5A15B] group-hover:bg-[#C5A15B] group-hover:text-[#092B25]">
          <Icon className="h-6 w-6 transition-transform duration-300 group-hover:rotate-3" />
        </div>

        <span className="inline-flex items-center gap-1.5 rounded-full border border-[#C5A15B]/25 bg-[#073D32]/85 px-3 py-1 text-[10px] font-bold tracking-[0.16em] text-[#C5A15B]">
          <Sparkles className="h-3 w-3" />
          <span>FINAL EXAM BANK</span>
        </span>
      </div>

      {/* Subject Index & English Title */}
      <div className="relative mt-6">
        <span className="font-mono text-[11px] font-semibold tracking-[0.2em] text-[#9AAE9F]">
          0{index + 1} · SUBJECT NODE
        </span>
        <h3 className="font-display mt-1 text-lg font-bold leading-snug text-[#F4F0E6] transition-colors duration-200 group-hover:text-[#E9E2D2]">
          {subject.title}
        </h3>
      </div>

      {/* Prominent Arabic Subject Name */}
      <div
        dir="rtl"
        lang="ar"
        className="relative mt-2.5 border-r-2 border-[#C5A15B]/55 pr-3 text-right transition-colors duration-200 group-hover:border-[#C5A15B]"
      >
        <p className="font-arabic text-xl font-bold leading-relaxed text-[#C5A15B] group-hover:text-[#F4F0E6]">
          {subject.arabicTitle}
        </p>
      </div>

      {/* Short English Description */}
      <p className="relative mt-3.5 flex-1 text-sm leading-relaxed text-[#9AAE9F] transition-colors duration-200 group-hover:text-[#E9E2D2]/90">
        {subject.description}
      </p>

      {/* Bottom Action Row */}
      <div className="relative mt-6 flex items-center justify-between border-t border-[#C5A15B]/15 pt-4 text-sm font-semibold text-[#E9E2D2] transition-colors duration-200 group-hover:border-[#C5A15B]/40 group-hover:text-[#C5A15B]">
        <span>Open Question Bank</span>
        <span className="flex h-8 w-8 items-center justify-center rounded-full border border-[#C5A15B]/25 bg-[#073D32]/80 text-[#C5A15B] transition-all duration-300 group-hover:translate-x-0.5 group-hover:-translate-y-0.5 group-hover:border-[#C5A15B] group-hover:bg-[#C5A15B] group-hover:text-[#092B25]">
          <ArrowUpRight className="h-4 w-4" />
        </span>
      </div>
    </a>
  );
}

// Six-subject academic portal grid
function SubjectsSection() {
  return (
    <section
      id="subjects"
      aria-labelledby="subjects-heading"
      className="relative z-10 mx-auto max-w-7xl scroll-mt-24 px-4 py-12 sm:px-6 sm:py-16 lg:px-8"
    >
      <div className="mx-auto max-w-2xl text-center">
        <span className="text-[11px] font-bold tracking-[0.22em] text-[#C5A15B] sm:text-xs">
          DEDICATED QUESTION BANKS
        </span>
        <h2
          id="subjects-heading"
          className="font-display mt-2 text-3xl font-extrabold tracking-tight text-[#F4F0E6] sm:text-4xl"
        >
          Explore Your Subjects
        </h2>
        <p className="mt-3 text-base leading-relaxed text-[#9AAE9F] sm:text-lg">
          Choose your subject and start practicing with its dedicated final exam
          question bank.
        </p>
      </div>

      <div className="mt-10 grid grid-cols-1 gap-6 sm:mt-12 md:grid-cols-2 lg:grid-cols-3 lg:gap-7">
        {SUBJECTS.map((subject, index) => (
          <SubjectCard key={subject.id} subject={subject} index={index} />
        ))}
      </div>
    </section>
  );
}

// Minimal premium footer with FULK sponsorship & academic encouragement
function Footer() {
  return (
    <footer className="relative z-10 mt-14 border-t border-[#C5A15B]/20 bg-[#092B25]/90 backdrop-blur-xl">
      <div className="mx-auto flex max-w-7xl flex-col items-center justify-between gap-6 px-4 py-10 text-center sm:px-6 md:flex-row md:text-left lg:px-8">
        <div>
          <p className="font-display text-sm font-bold tracking-wide text-[#F4F0E6] sm:text-base">
            Made for Students, Built for Success.
          </p>
          <p className="mt-1 text-sm font-medium text-[#C5A15B]">
            Good Luck in Your Final Exams!
          </p>
        </div>

        <div className="flex flex-col items-center md:items-end">
          <div className="inline-flex items-center gap-2 text-xs font-bold tracking-[0.14em] text-[#E9E2D2] sm:text-sm">
            <span>Powered by FULK</span>
            <span aria-hidden="true" className="text-[#C5A15B]">
              |
            </span>
            <span dir="rtl" lang="ar" className="font-arabic text-sm font-bold text-[#C5A15B]">
              برعاية فُلْك
            </span>
          </div>
          <p className="mt-1 text-xs text-[#9AAE9F]">
            Building meaningful digital experiences.
          </p>
        </div>
      </div>
    </footer>
  );
}

// Inject fonts, page title, emerald-and-gold SVG favicon, and subtle motion helpers
function usePortalHeadSetup() {
  useEffect(() => {
    try {
      document.title = 'FINAL EXAM HUB | Powered by FULK';

      // Load Inter, Plus Jakarta Sans, and Cairo fonts if not already present
      const fontId = 'final-exam-hub-fonts';
      if (!document.getElementById(fontId)) {
        const link = document.createElement('link');
        link.id = fontId;
        link.rel = 'stylesheet';
        link.href =
          'https://fonts.googleapis.com/css2?family=Cairo:wght@600;700;800&family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@700;800&display=swap';
        document.head.appendChild(link);
      }

      // Set emerald-and-gold SVG favicon
      const faviconId = 'final-exam-hub-favicon';
      let favicon = document.getElementById(faviconId);
      if (!favicon) {
        favicon = document.createElement('link');
        favicon.id = faviconId;
        favicon.rel = 'icon';
        favicon.type = 'image/svg+xml';
        document.head.appendChild(favicon);
      }
      const svgIcon = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64"><rect width="64" height="64" rx="16" fill="#073D32"/><rect x="3" y="3" width="58" height="58" rx="13" fill="none" stroke="#C5A15B" stroke-width="2.5"/><circle cx="32" cy="32" r="14" fill="none" stroke="#C5A15B" stroke-width="2"/><circle cx="32" cy="32" r="4" fill="#F4F0E6"/></svg>`;
      favicon.href = `data:image/svg+xml,${encodeURIComponent(svgIcon)}`;

      // Inject typography & subtle ambient animation CSS
      const styleId = 'final-exam-hub-styles';
      if (!document.getElementById(styleId)) {
        const style = document.createElement('style');
        style.id = styleId;
        style.textContent = `
          html {
            scroll-behavior: smooth;
            background-color: #073D32;
            color: #F4F0E6;
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
          }
          .font-display {
            font-family: 'Plus Jakarta Sans', 'Inter', system-ui, sans-serif;
          }
          .font-arabic {
            font-family: 'Cairo', system-ui, sans-serif;
          }
          @keyframes pulseGlow {
            0%, 100% { opacity: 0.75; transform: translate(-50%, -25%) scale(1); }
            50% { opacity: 1; transform: translate(-50%, -22%) scale(1.04); }
          }
          @keyframes floatSlowA {
            0%, 100% { transform: translate(0px, 0px); }
            50% { transform: translate(14px, -16px); }
          }
          @keyframes floatSlowB {
            0%, 100% { transform: translate(0px, 0px); }
            50% { transform: translate(-16px, 14px); }
          }
          @keyframes pingGold {
            75%, 100% { transform: scale(2.1); opacity: 0; }
          }
          .ambient-glow { animation: pulseGlow 9s ease-in-out infinite; }
          .ambient-float-a { animation: floatSlowA 11s ease-in-out infinite; }
          .ambient-float-b { animation: floatSlowB 13s ease-in-out infinite; }
          .status-ping { animation: pingGold 2.2s cubic-bezier(0, 0, 0.2, 1) infinite; }
          @media (prefers-reduced-motion: reduce) {
            html { scroll-behavior: auto; }
            .ambient-glow,
            .ambient-float-a,
            .ambient-float-b,
            .status-ping {
              animation: none !important;
            }
          }
        `;
        document.head.appendChild(style);
      }
    } catch {
      // Fail gracefully if head mutations are restricted in a sandboxed environment
    }
  }, []);
}

export default function App() {
  usePortalHeadSetup();

  const handleExploreSubjects = () => {
    const target = document.getElementById('subjects');
    if (target) {
      target.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }
  };

  return (
    <div className="relative min-h-screen overflow-x-clip bg-[#073D32] text-[#F4F0E6] selection:bg-[#C5A15B] selection:text-[#092B25]">
      <SpacetimeFabricCanvas />

      <div className="relative z-10 flex min-h-screen flex-col">
        <Navbar onExplore={handleExploreSubjects} />

        <main className="flex-1">
          <Hero onExplore={handleExploreSubjects} />
          <StatsStrip />
          <SubjectsSection />
        </main>

        <Footer />
      </div>
    </div>
  );
}
