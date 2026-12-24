<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>I love you, Bushra</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500;1,600&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: radial-gradient(circle at 50% 42%, #070b14 0%, #03060e 58%, #02040a 100%);
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            color: #fffaf0;
            user-select: none;
            touch-action: manipulation;
        }

        #scene-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            display: block;
            z-index: 1;
        }

        /* Top subtle interaction hint */
        .tap-hint {
            position: fixed;
            top: 1.15rem;
            left: 50%;
            transform: translateX(-50%);
            z-index: 20;
            font-size: 0.72rem;
            letter-spacing: 0.14em;
            text-transform: uppercase;
            color: rgba(248, 224, 182, 0.55);
            pointer-events: none;
            white-space: nowrap;
            text-shadow: 0 0 12px rgba(248, 213, 155, 0.25);
        }

        /* Centered cinematic intro text layer */
        .intro-layer {
            position: fixed;
            inset: 0;
            z-index: 10;
            pointer-events: none;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 2rem;
            text-align: center;
        }

        .intro-text {
            position: absolute;
            max-width: min(92vw, 720px);
            font-family: 'Cormorant Garamond', Georgia, 'Times New Roman', serif;
            font-style: italic;
            font-weight: 500;
            font-size: clamp(1.6rem, 5vw, 3rem);
            line-height: 1.42;
            letter-spacing: 0.025em;
            color: #fae6c3;
            text-shadow:
                0 0 18px rgba(248, 213, 155, 0.55),
                0 0 38px rgba(244, 167, 185, 0.28),
                0 2px 10px rgba(0, 0, 0, 0.65);
            opacity: 0;
            transform: translateY(18px) scale(0.98);
            filter: blur(8px);
            will-change: opacity, transform, filter;
        }

        /* Main message positioned below the 3D tree */
        .main-message-layer {
            position: fixed;
            left: 0;
            right: 0;
            bottom: clamp(4.75rem, 12vh, 7.2rem);
            z-index: 12;
            pointer-events: none;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 0 1.25rem;
            text-align: center;
        }

        .love-title {
            font-family: 'Cormorant Garamond', Georgia, 'Times New Roman', serif;
            font-style: italic;
            font-weight: 600;
            font-size: clamp(2.35rem, 7.4vw, 4.4rem);
            line-height: 1.15;
            letter-spacing: 0.03em;
            background: linear-gradient(
                115deg,
                #fffaf0 0%,
                #f8d59b 30%,
                #f6b6c5 55%,
                #f8d59b 80%,
                #fffaf0 100%
            );
            background-size: 220% auto;
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            filter:
                drop-shadow(0 0 16px rgba(248, 213, 155, 0.45))
                drop-shadow(0 0 34px rgba(244, 167, 185, 0.25));
            opacity: 0;
            transform: translateY(20px) scale(0.96);
            will-change: opacity, transform, background-position;
        }

        @keyframes shimmer {
            0% { background-position: 0% center; }
            100% { background-position: 220% center; }
        }

        .love-title.shimmering {
            animation: shimmer 5.5s linear infinite;
        }

        /* Sleek minimal controls at bottom */
        .controls {
            position: fixed;
            bottom: 1.35rem;
            left: 50%;
            transform: translateX(-50%);
            z-index: 25;
            display: flex;
            gap: 0.75rem;
            align-items: center;
        }

        .ctrl-btn {
            appearance: none;
            border: 1px solid rgba(248, 213, 155, 0.32);
            background: rgba(12, 18, 32, 0.52);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            color: rgba(255, 246, 229, 0.92);
            font-family: 'Inter', sans-serif;
            font-size: 0.8rem;
            font-weight: 500;
            letter-spacing: 0.08em;
            text-transform: uppercase;
            padding: 0.58rem 1.25rem;
            border-radius: 999px;
            cursor: pointer;
            transition: transform 0.2s ease, background 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.35);
        }

        .ctrl-btn:hover {
            background: rgba(248, 213, 155, 0.16);
            border-color: rgba(248, 213, 155, 0.65);
            box-shadow: 0 0 18px rgba(248, 213, 155, 0.22);
            transform: translateY(-1px);
        }

        .ctrl-btn:active {
            transform: scale(0.95);
        }
    </style>
</head>
<body>
    <canvas id="scene-canvas"></canvas>

    <div class="tap-hint">Tap anywhere for sparkles</div>

    <div class="intro-layer" aria-live="polite">
        <p id="intro-1" class="intro-text">From your lover Faris to his beloved Bushra.</p>
        <p id="intro-2" class="intro-text">My journey with you began on 11/11/23 and will continue forever.</p>
    </div>

    <div class="main-message-layer">
        <h1 id="main-title" class="love-title">I love you, Bushra</h1>
    </div>

    <div class="controls">
        <button id="replay-btn" class="ctrl-btn" type="button">Replay</button>
        <button id="magic-btn" class="ctrl-btn" type="button">Magic</button>
    </div>

    <script>
        (function () {
            'use strict';

            const canvas = document.getElementById('scene-canvas');
            const ctx = canvas.getContext('2d');
            const intro1El = document.getElementById('intro-1');
            const intro2El = document.getElementById('intro-2');
            const mainTitleEl = document.getElementById('main-title');
            const replayBtn = document.getElementById('replay-btn');
            const magicBtn = document.getElementById('magic-btn');

            let width = window.innerWidth;
            let height = window.innerHeight;
            let dpr = Math.min(window.devicePixelRatio || 1, 2);

            let sequenceStartTime = performance.now();
            let lastFrameTime = sequenceStartTime;

            let snowflakes = [];
            let treeParticles = [];
            let fairyLights = [];
            let ornaments = [];
            let trunkParticles = [];
            let groundParticles = [];
            let giftParticles = [];
            let bursts = [];

            // Smooth easing helper
            function easeOutCubic(t) {
                const c = Math.max(0, Math.min(1, t));
                return 1 - Math.pow(1 - c, 3);
            }

            function clamp01(v) {
                return Math.max(0, Math.min(1, v));
            }

            // Compute fade-in / hold / fade-out envelope
            function getTextEnvelope(t, start, fadeInEnd, holdEnd, fadeOutEnd) {
                if (t < start || t > fadeOutEnd) return 0;
                if (t < fadeInEnd) return easeOutCubic((t - start) / (fadeInEnd - start));
                if (t <= holdEnd) return 1;
                return 1 - easeOutCubic((t - holdEnd) / (fadeOutEnd - holdEnd));
            }

            function resizeCanvas() {
                width = window.innerWidth;
                height = window.innerHeight;
                dpr = Math.min(window.devicePixelRatio || 1, 2);

                canvas.width = Math.floor(width * dpr);
                canvas.height = Math.floor(height * dpr);
                canvas.style.width = width + 'px';
                canvas.style.height = height + 'px';

                ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
            }

            // Generate 2D falling snowflakes
            function initSnow() {
                snowflakes = [];
                const count = Math.max(90, Math.min(180, Math.floor((width * height) / 7500)));
                for (let i = 0; i < count; i++) {
                    snowflakes.push({
                        x: Math.random() * width,
                        y: Math.random() * height,
                        r: 0.9 + Math.random() * 2.8,
                        speedY: 22 + Math.random() * 48,
                        driftAmp: 12 + Math.random() * 28,
                        driftFreq: 0.4 + Math.random() * 0.9,
                        phase: Math.random() * Math.PI * 2,
                        alpha: 0.25 + Math.random() * 0.65
                    });
                }
            }

            // Generate 3D conical spiral particle tree + gift boxes
            function initTree() {
                treeParticles = [];
                fairyLights = [];
                ornaments = [];
                trunkParticles = [];
                groundParticles = [];
                giftParticles = [];

                // 1. Dark brown textured wooden trunk at the base
                for (let i = 0; i < 320; i++) {
                    const h = 0.80 + Math.random() * 0.21;
                    const angle = Math.random() * Math.PI * 2;
                    const r = 0.085 + (Math.random() - 0.5) * 0.02;
                    const shade = 0.7 + Math.random() * 0.5;
                    trunkParticles.push({
                        h: h,
                        angle: angle,
                        radius: r,
                        size: 1.4 + Math.random() * 1.4,
                        color: {
                            r: Math.floor(62 * shade),
                            g: Math.floor(38 * shade),
                            b: Math.floor(22 * shade)
                        },
                        twinklePhase: Math.random() * Math.PI * 2
                    });
                }

                // 2. Realistic 9-tier drooping pine bough layers
                const tiers = 9;
                const innerGreens = [
                    { r: 8, g: 41, b: 20 },    // #082914
                    { r: 15, g: 61, b: 32 }    // #0f3d20
                ];
                const midGreens = [
                    { r: 22, g: 92, b: 48 },
                    { r: 34, g: 118, b: 64 }
                ];
                const outerGreens = [
                    { r: 46, g: 125, b: 71 },  // #2e7d47
                    { r: 104, g: 184, b: 130 } // #68b882
                ];

                for (let t = 0; t < tiers; t++) {
                    const tierTop = 0.04 + (t / tiers) * 0.78;
                    const tierSpan = 0.14 + (t / tiers) * 0.08;
                    const maxTierRadius = 0.16 + Math.pow((t + 0.6) / tiers, 1.08) * 0.88;
                    const numBranches = Math.floor(7 + t * 2.2);

                    for (let b = 0; b < numBranches; b++) {
                        const branchBaseAngle = (b / numBranches) * Math.PI * 2 + (t * 0.52) + (Math.random() - 0.5) * 0.25;
                        const branchLenFactor = 0.82 + Math.random() * 0.26;
                        const dotsPerBranch = Math.floor(38 + t * 8);

                        for (let d = 0; d < dotsPerBranch; d++) {
                            const u = Math.pow(Math.random(), 0.75); // 0 = trunk center, 1 = branch tip
                            const spreadAngle = branchBaseAngle + (Math.random() - 0.5) * (0.28 + u * 0.22);
                            const r = u * maxTierRadius * branchLenFactor;

                            // Natural parabolic droop curving outward and slightly downward
                            const droop = Math.pow(u, 1.65) * tierSpan * (0.85 + Math.random() * 0.28);
                            const needleScatter = (Math.random() - 0.5) * (0.025 + u * 0.032);
                            const h = Math.min(0.95, tierTop + droop + needleScatter);

                            // Depth shading: darker inside, emerald/frost-tipped on outer edges
                            let col;
                            let size;
                            let isFrost = false;
                            if (u < 0.38) {
                                col = innerGreens[Math.floor(Math.random() * innerGreens.length)];
                                size = 1.5 + Math.random() * 1.4;
                            } else if (u < 0.74) {
                                col = midGreens[Math.floor(Math.random() * midGreens.length)];
                                size = 1.3 + Math.random() * 1.3;
                            } else {
                                if (Math.random() < 0.22) {
                                    // Subtle icy white frost tip on outer bough edge
                                    col = { r: 220, g: 240, b: 235 };
                                    size = 1.1 + Math.random() * 1.0;
                                    isFrost = true;
                                } else {
                                    col = outerGreens[Math.floor(Math.random() * outerGreens.length)];
                                    size = 1.1 + Math.random() * 1.2;
                                }
                            }

                            treeParticles.push({
                                h: h,
                                angle: spreadAngle,
                                radius: r,
                                size: size,
                                color: col,
                                isFrost: isFrost,
                                twinkleSpeed: isFrost ? (1.8 + Math.random() * 2.2) : (0.6 + Math.random() * 1.2),
                                twinklePhase: Math.random() * Math.PI * 2,
                                baseAlpha: isFrost ? (0.72 + Math.random() * 0.28) : (0.78 + Math.random() * 0.22)
                            });
                        }

                        // 3. Natural glossy spherical ornaments on outer branch halves
                        if (Math.random() < 0.42 && t >= 1) {
                            const ou = 0.58 + Math.random() * 0.34;
                            const oradius = ou * maxTierRadius * branchLenFactor;
                            const odroop = Math.pow(ou, 1.65) * tierSpan;
                            const oh = Math.min(0.92, tierTop + odroop + 0.018);
                            const oPick = Math.random();
                            let oColor;
                            if (oPick < 0.36) oColor = { r: 242, g: 196, b: 92, glow: '255, 215, 110' };       // Metallic Gold
                            else if (oPick < 0.72) oColor = { r: 196, g: 32, b: 56, glow: '230, 58, 82' };    // Deep Crimson
                            else oColor = { r: 238, g: 162, b: 178, glow: '246, 178, 194' };                  // Rose Gold

                            ornaments.push({
                                h: oh,
                                angle: branchBaseAngle + (Math.random() - 0.5) * 0.14,
                                radius: oradius,
                                size: 3.6 + Math.random() * 2.2,
                                color: oColor
                            });
                        }
                    }
                }

                // 4. Warm glowing fairy lights wrapped in a smooth spiral around the tree
                const totalLights = 165;
                const lightTurns = 8.5;
                for (let i = 0; i < totalLights; i++) {
                    const p = i / (totalLights - 1);
                    const h = 0.07 + p * 0.82;
                    const angle = p * lightTurns * Math.PI * 2;
                    const radius = (0.14 + Math.pow(p, 1.05) * 0.90) * (0.94 + 0.08 * Math.sin(p * Math.PI * 16));
                    fairyLights.push({
                        h: h,
                        angle: angle,
                        radius: radius,
                        size: 2.1 + Math.random() * 1.1,
                        phase: Math.random() * Math.PI * 2,
                        speed: 2.2 + Math.random() * 2.8
                    });
                }

                // 5. Softly glowing snowy ground disc at the base
                for (let i = 0; i < 650; i++) {
                    const r = Math.pow(Math.random(), 0.62) * 1.32;
                    const angle = Math.random() * Math.PI * 2;
                    const alpha = (1 - r / 1.42) * (0.28 + Math.random() * 0.45);
                    groundParticles.push({
                        angle: angle,
                        radius: r,
                        h: 0.99 + (Math.random() - 0.5) * 0.015,
                        size: 1.0 + Math.random() * 1.9,
                        alpha: alpha
                    });
                }

                // 6. Glowing 3D gift boxes around the base with metallic ribbons
                const boxes = [
                    { cx: -0.46, cz: 0.28, w: 0.19, h: 0.15, d: 0.19, body: [178, 32, 58], ribbon: [255, 224, 140] },
                    { cx: 0.44, cz: 0.24, w: 0.18, h: 0.14, d: 0.18, body: [24, 118, 78], ribbon: [255, 228, 160] },
                    { cx: -0.14, cz: 0.50, w: 0.21, h: 0.16, d: 0.18, body: [216, 162, 102], ribbon: [246, 150, 175] },
                    { cx: 0.20, cz: -0.38, w: 0.17, h: 0.13, d: 0.17, body: [110, 138, 206], ribbon: [255, 232, 178] }
                ];

                boxes.forEach((box) => {
                    const dotsPerBox = 160;
                    for (let i = 0; i < dotsPerBox; i++) {
                        const face = Math.floor(Math.random() * 3);
                        let lx = (Math.random() - 0.5) * box.w;
                        let ly = Math.random() * box.h;
                        let lz = (Math.random() - 0.5) * box.d;
                        if (face === 0) lx = (Math.random() < 0.5 ? -0.5 : 0.5) * box.w;
                        else if (face === 1) lz = (Math.random() < 0.5 ? -0.5 : 0.5) * box.d;
                        else ly = box.h;

                        const isRibbon = Math.abs(lx) < box.w * 0.15 || Math.abs(lz) < box.d * 0.15;
                        const col = isRibbon ? box.ribbon : box.body;

                        giftParticles.push({
                            x: box.cx + lx,
                            y: 1.0 - ly,
                            z: box.cz + lz,
                            color: { r: col[0], g: col[1], b: col[2] },
                            size: isRibbon ? (1.5 + Math.random() * 1.0) : (1.3 + Math.random() * 0.9),
                            isRibbon: isRibbon,
                            phase: Math.random() * Math.PI * 2
                        });
                    }
                });
            }

            // Spawn interactive golden/pink hearts & sparkles
            function spawnBurst(x, y, count) {
                for (let i = 0; i < count; i++) {
                    const angle = Math.random() * Math.PI * 2;
                    const speed = 45 + Math.random() * 160;
                    const isHeart = Math.random() < 0.45;
                    const isPink = Math.random() < 0.55;
                    bursts.push({
                        x: x,
                        y: y,
                        vx: Math.cos(angle) * speed,
                        vy: Math.sin(angle) * speed - 35,
                        life: 1,
                        decay: 0.55 + Math.random() * 0.55,
                        size: isHeart ? (7 + Math.random() * 7) : (2 + Math.random() * 3.5),
                        isHeart: isHeart,
                        color: isPink ? '244, 167, 185' : '255, 222, 148',
                        rot: Math.random() * Math.PI * 2,
                        rotSpeed: (Math.random() - 0.5) * 3
                    });
                }
            }

            function drawHeart(x, y, size, color, alpha, rot) {
                ctx.save();
                ctx.translate(x, y);
                ctx.rotate(rot);
                ctx.scale(size / 14, size / 14);
                ctx.beginPath();
                ctx.moveTo(0, 4);
                ctx.bezierCurveTo(-1, 1, -7, -2, -7, -6);
                ctx.bezierCurveTo(-7, -10, -2, -11, 0, -7);
                ctx.bezierCurveTo(2, -11, 7, -10, 7, -6);
                ctx.bezierCurveTo(7, -2, 1, 1, 0, 4);
                ctx.closePath();
                ctx.fillStyle = `rgba(${color}, ${alpha})`;
                ctx.shadowColor = `rgba(${color}, ${alpha * 0.9})`;
                ctx.shadowBlur = 12;
                ctx.fill();
                ctx.restore();
            }

            function drawStar(cx, cy, spikes, outerR, innerR, alpha, pulse) {
                if (alpha <= 0.01) return;
                ctx.save();
                ctx.translate(cx, cy);

                // Warm radial halo behind star
                const halo = ctx.createRadialGradient(0, 0, 2, 0, 0, outerR * 3.2);
                halo.addColorStop(0, `rgba(255, 240, 190, ${0.75 * alpha * pulse})`);
                halo.addColorStop(0.35, `rgba(248, 210, 120, ${0.32 * alpha * pulse})`);
                halo.addColorStop(1, 'rgba(248, 210, 120, 0)');
                ctx.fillStyle = halo;
                ctx.beginPath();
                ctx.arc(0, 0, outerR * 3.2, 0, Math.PI * 2);
                ctx.fill();

                // 5-point golden star shape
                let rot = (Math.PI / 2) * 3;
                const step = Math.PI / spikes;
                ctx.beginPath();
                ctx.moveTo(0, -outerR);
                for (let i = 0; i < spikes; i++) {
                    ctx.lineTo(Math.cos(rot) * outerR, Math.sin(rot) * outerR);
                    rot += step;
                    ctx.lineTo(Math.cos(rot) * innerR, Math.sin(rot) * innerR);
                    rot += step;
                }
                ctx.closePath();
                ctx.fillStyle = `rgba(255, 238, 170, ${alpha})`;
                ctx.shadowColor = `rgba(255, 215, 110, ${alpha})`;
                ctx.shadowBlur = 20;
                ctx.fill();
                ctx.restore();
            }

            function updateDOMTimeline(elapsed) {
                // 1. Intro Text 1: 0.0s - 4.2s (fade in 0-1.2, hold 1.2-3.2, fade out 3.2-4.2)
                const e1 = getTextEnvelope(elapsed, 0.0, 1.2, 3.2, 4.2);
                intro1El.style.opacity = e1.toFixed(3);
                intro1El.style.transform = `translateY(${((1 - e1) * 16).toFixed(1)}px) scale(${(0.97 + e1 * 0.03).toFixed(3)})`;
                intro1El.style.filter = `blur(${((1 - e1) * 7).toFixed(1)}px)`;

                // 2. Intro Text 2: 4.2s - 9.2s (fade in 4.2-5.4, hold 5.4-8.0, fade out 8.0-9.2)
                const e2 = getTextEnvelope(elapsed, 4.2, 5.4, 8.0, 9.2);
                intro2El.style.opacity = e2.toFixed(3);
                intro2El.style.transform = `translateY(${((1 - e2) * 16).toFixed(1)}px) scale(${(0.97 + e2 * 0.03).toFixed(3)})`;
                intro2El.style.filter = `blur(${((1 - e2) * 7).toFixed(1)}px)`;

                // 4. Main Message: 11.2s onward (smooth fade-in + subtle floating motion)
                if (elapsed >= 11.2) {
                    const p = easeOutCubic((elapsed - 11.2) / 1.8);
                    const floatY = Math.sin((elapsed - 11.2) * 1.6) * 5;
                    mainTitleEl.style.opacity = p.toFixed(3);
                    mainTitleEl.style.transform = `translateY(${((1 - p) * 20 + floatY).toFixed(1)}px) scale(${(0.95 + p * 0.05).toFixed(3)})`;
                    if (!mainTitleEl.classList.contains('shimmering')) {
                        mainTitleEl.classList.add('shimmering');
                    }
                } else {
                    mainTitleEl.style.opacity = '0';
                    mainTitleEl.style.transform = 'translateY(20px) scale(0.95)';
                    mainTitleEl.classList.remove('shimmering');
                }
            }

            function render(now) {
                requestAnimationFrame(render);

                const dt = Math.min(0.05, (now - lastFrameTime) / 1000);
                lastFrameTime = now;
                const elapsed = (now - sequenceStartTime) / 1000;

                // Midnight radial background
                const bg = ctx.createRadialGradient(
                    width * 0.5, height * 0.42, 10,
                    width * 0.5, height * 0.45, Math.max(width, height) * 0.78
                );
                bg.addColorStop(0, '#070b14');
                bg.addColorStop(0.58, '#03060e');
                bg.addColorStop(1, '#02040a');
                ctx.fillStyle = bg;
                ctx.fillRect(0, 0, width, height);

                // Update DOM text state machine
                updateDOMTimeline(elapsed);

                // 1. Continuous 2D snowflakes from frame 1
                for (let i = 0; i < snowflakes.length; i++) {
                    const s = snowflakes[i];
                    s.y += s.speedY * dt;
                    s.x += Math.sin(elapsed * s.driftFreq + s.phase) * s.driftAmp * dt;

                    if (s.y > height + 8) {
                        s.y = -8;
                        s.x = Math.random() * width;
                    }
                    if (s.x > width + 10) s.x = -10;
                    if (s.x < -10) s.x = width + 10;

                    ctx.beginPath();
                    ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(240, 246, 255, ${s.alpha})`;
                    ctx.fill();
                }

                // 3. 3D Particle Christmas Tree (8.8s onward)
                if (elapsed >= 8.8) {
                    const treeElapsed = elapsed - 8.8;
                    const overallFade = easeOutCubic(treeElapsed / 2.2);
                    // Top-to-bottom wave reveal finishes by t=12.0s (treeElapsed = 3.2s)
                    const waveFront = clamp01(treeElapsed / 3.2);

                    const treeHeight = Math.min(height * 0.52, 430);
                    const maxRadius = Math.min(width * 0.34, treeHeight * 0.48);
                    const centerX = width * 0.5;
                    const topY = height * 0.16;
                    const perspective = 620;

                    // Gentle continuous rotation
                    const baseRotation = treeElapsed * 0.48;

                    // Soft atmospheric emerald glow behind the tree
                    const treeGlow = ctx.createRadialGradient(
                        centerX, topY + treeHeight * 0.55, 8,
                        centerX, topY + treeHeight * 0.55, treeHeight * 0.72
                    );
                    treeGlow.addColorStop(0, `rgba(26, 120, 95, ${0.18 * overallFade})`);
                    treeGlow.addColorStop(0.6, `rgba(18, 52, 70, ${0.06 * overallFade})`);
                    treeGlow.addColorStop(1, 'rgba(0, 0, 0, 0)');
                    ctx.fillStyle = treeGlow;
                    ctx.fillRect(0, 0, width, height);

                    // Top golden 5-point star
                    const starPulse = 0.88 + 0.12 * Math.sin(elapsed * 3.8);
                    drawStar(centerX, topY - 4, 5, Math.max(14, treeHeight * 0.048), Math.max(6.5, treeHeight * 0.022), overallFade, starPulse);

                    // Collect depth-sorted 3D items for realistic occlusion
                    const drawList = [];

                    // Ground snowy disc
                    const groundReveal = clamp01((waveFront - 0.68) / 0.32);
                    if (groundReveal > 0.01) {
                        for (let i = 0; i < groundParticles.length; i++) {
                            const g = groundParticles[i];
                            const rotAngle = g.angle + baseRotation * 0.45;
                            const x3d = Math.cos(rotAngle) * g.radius * maxRadius;
                            const z3d = Math.sin(rotAngle) * g.radius * maxRadius;
                            const y3d = g.h * treeHeight;
                            const scale = perspective / (perspective + z3d + 120);
                            drawList.push({
                                type: 'ground',
                                z: z3d + 40,
                                sx: centerX + x3d * scale,
                                sy: topY + y3d * scale,
                                r: Math.max(0.7, g.size * scale),
                                alpha: g.alpha * overallFade * groundReveal
                            });
                        }
                    }

                    // Wooden trunk
                    for (let i = 0; i < trunkParticles.length; i++) {
                        const tp = trunkParticles[i];
                        const pReveal = clamp01((waveFront * 1.18 - tp.h) / 0.22);
                        if (pReveal <= 0.01) continue;
                        const rotAngle = tp.angle + baseRotation;
                        const x3d = Math.cos(rotAngle) * tp.radius * maxRadius;
                        const z3d = Math.sin(rotAngle) * tp.radius * maxRadius;
                        const y3d = tp.h * treeHeight;
                        const scale = perspective / (perspective + z3d + 120);
                        drawList.push({
                            type: 'dot',
                            z: z3d,
                            sx: centerX + x3d * scale,
                            sy: topY + y3d * scale,
                            r: Math.max(0.9, tp.size * scale),
                            color: tp.color,
                            alpha: 0.9 * overallFade * pReveal
                        });
                    }

                    // Pine needle particles
                    for (let i = 0; i < treeParticles.length; i++) {
                        const p = treeParticles[i];
                        const particleReveal = clamp01((waveFront * 1.18 - p.h) / 0.22);
                        if (particleReveal <= 0.01) continue;

                        const rotAngle = p.angle + baseRotation + p.h * 0.22;
                        const x3d = Math.cos(rotAngle) * p.radius * maxRadius;
                        const z3d = Math.sin(rotAngle) * p.radius * maxRadius;
                        const y3d = p.h * treeHeight;
                        const scale = perspective / (perspective + z3d + 120);

                        const twinkle = p.isFrost
                            ? (0.72 + 0.28 * Math.sin(elapsed * p.twinkleSpeed + p.twinklePhase))
                            : (0.88 + 0.12 * Math.sin(elapsed * p.twinkleSpeed + p.twinklePhase));
                        const alpha = p.baseAlpha * twinkle * overallFade * particleReveal * (0.55 + 0.45 * scale);

                        drawList.push({
                            type: 'dot',
                            z: z3d,
                            sx: centerX + x3d * scale,
                            sy: topY + y3d * scale,
                            r: Math.max(0.75, p.size * scale),
                            color: p.color,
                            alpha: alpha
                        });
                    }

                    // Glossy spherical ornaments
                    for (let i = 0; i < ornaments.length; i++) {
                        const o = ornaments[i];
                        const oReveal = clamp01((waveFront * 1.18 - o.h) / 0.22);
                        if (oReveal <= 0.01) continue;

                        const rotAngle = o.angle + baseRotation + o.h * 0.22;
                        const x3d = Math.cos(rotAngle) * o.radius * maxRadius;
                        const z3d = Math.sin(rotAngle) * o.radius * maxRadius;
                        const y3d = o.h * treeHeight;
                        const scale = perspective / (perspective + z3d + 120);

                        drawList.push({
                            type: 'ornament',
                            z: z3d - 4,
                            sx: centerX + x3d * scale,
                            sy: topY + y3d * scale,
                            r: Math.max(2.0, o.size * scale),
                            color: o.color,
                            alpha: overallFade * oReveal
                        });
                    }

                    // Spiral warm fairy lights
                    for (let i = 0; i < fairyLights.length; i++) {
                        const fl = fairyLights[i];
                        const flReveal = clamp01((waveFront * 1.18 - fl.h) / 0.22);
                        if (flReveal <= 0.01) continue;

                        const rotAngle = fl.angle + baseRotation + fl.h * 0.22;
                        const x3d = Math.cos(rotAngle) * fl.radius * maxRadius;
                        const z3d = Math.sin(rotAngle) * fl.radius * maxRadius;
                        const y3d = fl.h * treeHeight;
                        const scale = perspective / (perspective + z3d + 120);
                        const twinkle = 0.52 + 0.48 * Math.sin(elapsed * fl.speed + fl.phase);

                        drawList.push({
                            type: 'light',
                            z: z3d - 6,
                            sx: centerX + x3d * scale,
                            sy: topY + y3d * scale,
                            r: Math.max(1.2, fl.size * scale),
                            alpha: overallFade * flReveal * twinkle
                        });
                    }

                    // Gift boxes at the base
                    const giftReveal = clamp01((waveFront - 0.72) / 0.28);
                    if (giftReveal > 0.01) {
                        for (let i = 0; i < giftParticles.length; i++) {
                            const g = giftParticles[i];
                            const gx = g.x * maxRadius * 1.15;
                            const gz = g.z * maxRadius * 1.15;
                            const rx = gx * Math.cos(baseRotation) - gz * Math.sin(baseRotation);
                            const rz = gx * Math.sin(baseRotation) + gz * Math.cos(baseRotation);
                            const gy = g.y * treeHeight;

                            const scale = perspective / (perspective + rz + 120);
                            const alpha = (g.isRibbon ? (0.85 + 0.15 * Math.sin(elapsed * 3.0 + g.phase)) : 0.88) * overallFade * giftReveal;

                            drawList.push({
                                type: 'dot',
                                z: rz,
                                sx: centerX + rx * scale,
                                sy: topY + gy * scale,
                                r: Math.max(0.85, g.size * scale),
                                color: g.color,
                                alpha: alpha
                            });
                        }
                    }

                    // Painter's algorithm sort: back to front
                    drawList.sort((a, b) => b.z - a.z);

                    for (let i = 0; i < drawList.length; i++) {
                        const item = drawList[i];
                        if (item.type === 'ground') {
                            ctx.beginPath();
                            ctx.arc(item.sx, item.sy, item.r, 0, Math.PI * 2);
                            ctx.fillStyle = `rgba(218, 236, 255, ${item.alpha.toFixed(3)})`;
                            ctx.fill();
                        } else if (item.type === 'dot') {
                            ctx.beginPath();
                            ctx.arc(item.sx, item.sy, item.r, 0, Math.PI * 2);
                            ctx.fillStyle = `rgba(${item.color.r}, ${item.color.g}, ${item.color.b}, ${item.alpha.toFixed(3)})`;
                            ctx.fill();
                        } else if (item.type === 'ornament') {
                            ctx.save();
                            ctx.beginPath();
                            ctx.arc(item.sx, item.sy, item.r, 0, Math.PI * 2);
                            ctx.fillStyle = `rgba(${item.color.r}, ${item.color.g}, ${item.color.b}, ${item.alpha.toFixed(3)})`;
                            ctx.shadowColor = `rgba(${item.color.glow}, ${(item.alpha * 0.55).toFixed(3)})`;
                            ctx.shadowBlur = 7;
                            ctx.fill();
                            // Tiny white specular highlight for glossy glass look
                            ctx.shadowBlur = 0;
                            ctx.beginPath();
                            ctx.arc(item.sx - item.r * 0.32, item.sy - item.r * 0.32, Math.max(0.7, item.r * 0.32), 0, Math.PI * 2);
                            ctx.fillStyle = `rgba(255, 255, 255, ${(item.alpha * 0.85).toFixed(3)})`;
                            ctx.fill();
                            ctx.restore();
                        } else if (item.type === 'light') {
                            const grad = ctx.createRadialGradient(item.sx, item.sy, 0, item.sx, item.sy, item.r * 3.4);
                            grad.addColorStop(0, `rgba(255, 248, 215, ${item.alpha.toFixed(3)})`);
                            grad.addColorStop(0.35, `rgba(255, 205, 110, ${(item.alpha * 0.55).toFixed(3)})`);
                            grad.addColorStop(1, 'rgba(255, 180, 70, 0)');
                            ctx.fillStyle = grad;
                            ctx.beginPath();
                            ctx.arc(item.sx, item.sy, item.r * 3.4, 0, Math.PI * 2);
                            ctx.fill();
                        }
                    }
                }

                // Interactive hearts & sparkles
                for (let i = bursts.length - 1; i >= 0; i--) {
                    const b = bursts[i];
                    b.x += b.vx * dt;
                    b.y += b.vy * dt;
                    b.vy += 90 * dt; // Gentle gravity
                    b.rot += b.rotSpeed * dt;
                    b.life -= b.decay * dt;

                    if (b.life <= 0) {
                        bursts.splice(i, 1);
                        continue;
                    }

                    if (b.isHeart) {
                        drawHeart(b.x, b.y, b.size, b.color, b.life, b.rot);
                    } else {
                        ctx.beginPath();
                        ctx.arc(b.x, b.y, b.size * b.life, 0, Math.PI * 2);
                        ctx.fillStyle = `rgba(${b.color}, ${b.life})`;
                        ctx.fill();
                    }
                }
            }

            // Events
            window.addEventListener('resize', () => {
                resizeCanvas();
                initSnow();
            });

            canvas.addEventListener('pointerdown', (e) => {
                spawnBurst(e.clientX, e.clientY, 22);
            });

            replayBtn.addEventListener('click', (e) => {
                e.stopPropagation();
                sequenceStartTime = performance.now();
                mainTitleEl.classList.remove('shimmering');
                bursts = [];
            });

            magicBtn.addEventListener('click', (e) => {
                e.stopPropagation();
                spawnBurst(width * 0.5, height * 0.38, 36);
                spawnBurst(width * 0.36, height * 0.5, 18);
                spawnBurst(width * 0.64, height * 0.5, 18);
            });

            // Start immediately
            resizeCanvas();
            initSnow();
            initTree();
            requestAnimationFrame(render);
        })();
    </script>
</body>
</html>