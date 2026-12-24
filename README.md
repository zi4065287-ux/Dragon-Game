<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Skeletal Ink Dragon Animation</title>
    <style>
        /* Full-viewport reset with cinematic black letterbox bars */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #050505;
            user-select: none;
            -webkit-user-select: none;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        /* Top and bottom solid black cinematic framing (10% each) */
        .letterbox {
            width: 100%;
            height: 10vh;
            background-color: #050505;
            flex-shrink: 0;
            z-index: 10;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* English credit caption inside bottom cinematic bar */
        .credit-text {
            color: rgba(236, 234, 226, 0.88);
            font-family: "Inter", Arial, sans-serif;
            font-size: clamp(0.85rem, 1.5vw, 1.15rem);
            letter-spacing: 0.14em;
            text-transform: capitalize;
        }

        #canvas-wrapper {
            position: relative;
            width: 100%;
            height: 80vh;
            background-color: #dcdad1;
            overflow: hidden;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
            cursor: none;
        }
    </style>
</head>
<body>
    <div class="letterbox"></div>
    <div id="canvas-wrapper">
        <canvas id="canvas"></canvas>
    </div>
    <div class="letterbox">
        <span class="credit-text">Present by Zohurul Islam</span>
    </div>

    <script>
        /**
         * Sumi-e Japanese Ink-Wash Skeletal Dragon Animation
         * - Sharp, sleek, pointed arrowhead skull with nostril pinpricks & V-collar neck spike
         * - Extended long, flowing serrated/notched spine with backward-curving ink-wash claw hooks
         * - 2 pairs of smart, slender double-lined skeletal limbs/wings with tapered calligraphic rays
         * - Fluid Inverse Kinematics (IK) mouse-following & idle swimming physics
         */

        const wrapper = document.getElementById('canvas-wrapper');
        const canvas = document.getElementById('canvas');
        const ctx = canvas.getContext('2d');

        let width, height, dpr;
        let paperPattern = null;

        // Pointer state for smooth tracking & dragging
        const pointer = {
            x: 0,
            y: 0,
            visible: false,
            active: false,
            isDragging: false,
            lastMoveTime: 0
        };

        // Extended long dragon length (more vertebrae & wider spacing for a much longer body/tail)
        const CONFIG = {
            numSegments: 105,
            baseSpacing: 22.0,
            limbNodes: [12, 36],         // Front larger wing girdle & rear smaller wing girdle
            maxTurnRate: 0.088,
            baseSpeed: 5.4,
            swimWaveFreq: 0.0052,
            swimWaveAmp: 0.14
        };

        const segments = [];
        const limbPairs = [];

        /**
         * Generates subtle warm parchment paper grain (#dcdad1)
         */
        function createPaperTexture() {
            const off = document.createElement('canvas');
            off.width = 180;
            off.height = 180;
            const oCtx = off.getContext('2d');

            oCtx.fillStyle = '#dcdad1';
            oCtx.fillRect(0, 0, 180, 180);

            const img = oCtx.getImageData(0, 0, 180, 180);
            const data = img.data;
            for (let i = 0; i < data.length; i += 4) {
                const n = (Math.random() - 0.5) * 9;
                data[i] = Math.min(255, Math.max(0, data[i] + n));
                data[i + 1] = Math.min(255, Math.max(0, data[i + 1] + n));
                data[i + 2] = Math.min(255, Math.max(0, data[i + 2] + n));
            }
            oCtx.putImageData(img, 0, 0);
            return ctx.createPattern(off, 'repeat');
        }

        /**
         * Initializes the scaled-up creature in the exact C/S-curved pose from the screenshot
         */
        function initCreature() {
            segments.length = 0;
            limbPairs.length = 0;

            const startX = width * 0.78;
            const startY = height * 0.52;
            let angle = -Math.PI * 0.56; // Head pointing upward-left

            for (let i = 0; i < CONFIG.numSegments; i++) {
                const t = i / (CONFIG.numSegments - 1);
                const spacing = CONFIG.baseSpacing * (1 - t * 0.42);

                const prev = i === 0 ? { x: startX, y: startY } : segments[i - 1];
                if (i > 0) {
                    angle -= 0.068 + Math.sin(i * 0.075) * 0.014;
                }

                const x = i === 0 ? startX : prev.x - Math.cos(angle) * spacing;
                const y = i === 0 ? startY : prev.y - Math.sin(angle) * spacing;

                // Scaled-up spine thickness profile (~1.6x) tapering smoothly to a needle-sharp tail
                let size = 23.5 * Math.pow(1 - t, 0.72);
                if (i < 3) size *= (0.88 + i * 0.05);

                segments.push({
                    x,
                    y,
                    angle,
                    spacing,
                    size,
                    angularVel: 0,
                    speedRatio: 0
                });
            }

            // Initialize front (larger) and rear (smaller) graceful sweeping skeletal wings
            CONFIG.limbNodes.forEach((segIdx, pairIdx) => {
                const isFront = pairIdx === 0;
                const rayCount = isFront ? 8 : 7;
                const baseLength = isFront ? 265 : 205;

                const createSideRays = () => {
                    const rays = [];
                    for (let r = 0; r < rayCount; r++) {
                        const ratio = r / (rayCount - 1);
                        rays.push({
                            ratio,
                            length: baseLength * (1.08 - ratio * 0.36),
                            dynamicLag: 0,
                            lagVel: 0,
                            thickness: isFront ? (4.6 - ratio * 1.15) : (3.9 - ratio * 1.0)
                        });
                    }
                    return rays;
                };

                limbPairs.push({
                    segIndex: segIdx,
                    isFront,
                    left: createSideRays(),
                    right: createSideRays()
                });
            });

            pointer.x = width * 0.75;
            pointer.y = height * 0.34;
        }

        function resize() {
            const rect = wrapper.getBoundingClientRect();
            dpr = Math.min(window.devicePixelRatio || 1, 2);
            width = rect.width;
            height = rect.height;

            canvas.width = Math.floor(width * dpr);
            canvas.height = Math.floor(height * dpr);
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

            if (!paperPattern) {
                paperPattern = createPaperTexture();
            }
        }

        function normalizeAngle(a) {
            while (a > Math.PI) a -= Math.PI * 2;
            while (a < -Math.PI) a += Math.PI * 2;
            return a;
        }

        /**
         * Inverse Kinematics (IK) spine physics & spring-lag limb articulation
         */
        function update(time) {
            const head = segments[0];
            const idleTime = time - pointer.lastMoveTime;

            let targetX, targetY;
            if (pointer.active && (pointer.isDragging || idleTime < 5500)) {
                targetX = pointer.x;
                targetY = pointer.y;
            } else {
                // Smooth figure-8 autonomous swim when cursor is idle
                const t = time * 0.00072;
                targetX = width * 0.5 + Math.cos(t) * (width * 0.28);
                targetY = height * 0.5 + Math.sin(t * 2) * (height * 0.24);
            }

            const dx = targetX - head.x;
            const dy = targetY - head.y;
            const dist = Math.hypot(dx, dy);

            if (dist > 16) {
                const desiredAngle = Math.atan2(dy, dx);
                const slitherWave = Math.sin(time * CONFIG.swimWaveFreq) * CONFIG.swimWaveAmp * Math.min(1, dist / 85);
                const angleDiff = normalizeAngle(desiredAngle - head.angle + slitherWave);

                const speedScale = Math.min(1, (dist - 16) / 95);
                const speed = CONFIG.baseSpeed * (0.24 + 0.76 * speedScale);

                const prevAngle = head.angle;
                head.angle += Math.max(-CONFIG.maxTurnRate, Math.min(CONFIG.maxTurnRate, angleDiff * 0.13));
                head.angularVel = normalizeAngle(head.angle - prevAngle);
                head.speedRatio = speedScale;

                head.x += Math.cos(head.angle) * speed;
                head.y += Math.sin(head.angle) * speed;
            } else {
                head.angularVel *= 0.85;
                head.speedRatio *= 0.9;
            }

            // Follow-the-leader IK chain along all 72 deeply serrated vertebrae
            for (let i = 1; i < segments.length; i++) {
                const seg = segments[i];
                const leader = segments[i - 1];

                const sdx = leader.x - seg.x;
                const sdy = leader.y - seg.y;
                let targetSegAngle = Math.atan2(sdy, sdx);

                const waveOffset = Math.sin(time * CONFIG.swimWaveFreq - i * 0.24) * 0.025 * (i / segments.length);
                targetSegAngle += waveOffset;

                const relDiff = normalizeAngle(targetSegAngle - leader.angle);
                const maxBend = 0.24;
                const clamped = Math.max(-maxBend, Math.min(maxBend, relDiff));
                const nextAngle = leader.angle + clamped;

                seg.angularVel = normalizeAngle(nextAngle - seg.angle);
                seg.angle = nextAngle;
                seg.speedRatio = leader.speedRatio;

                seg.x = leader.x - Math.cos(seg.angle) * seg.spacing;
                seg.y = leader.y - Math.sin(seg.angle) * seg.spacing;
            }

            // Graceful wing rowing & spring-lag undulation proportional to movement speed
            limbPairs.forEach((pair) => {
                const nodeSeg = segments[pair.segIndex];
                const turnTorque = nodeSeg.angularVel * 11.5;
                const strokeFreq = 0.0042 + nodeSeg.speedRatio * 0.0032;
                const strokeAmp = 0.048 + nodeSeg.speedRatio * 0.055;
                const gentleRow = Math.sin(time * strokeFreq - pair.segIndex * 0.3) * strokeAmp;

                [pair.left, pair.right].forEach((sideRays, sIdx) => {
                    const sideSign = sIdx === 0 ? -1 : 1;
                    sideRays.forEach((ray, rIdx) => {
                        const flex = 1 + rIdx * 0.085;
                        const targetLag = (-turnTorque + gentleRow * sideSign) * flex;
                        const force = (targetLag - ray.dynamicLag) * 0.085;
                        ray.lagVel = (ray.lagVel + force) * 0.81;
                        ray.dynamicLag += ray.lagVel;
                    });
                });
            });
        }

        /**
         * Renders warm beige parchment paper (#dcdad1) with subtle vignette
         */
        function drawBackground() {
            if (paperPattern) {
                ctx.fillStyle = paperPattern;
                ctx.fillRect(0, 0, width, height);
            } else {
                ctx.fillStyle = '#dcdad1';
                ctx.fillRect(0, 0, width, height);
            }

            const cx = width * 0.5;
            const cy = height * 0.5;
            const maxR = Math.hypot(cx, cy);
            const vig = ctx.createRadialGradient(cx, cy, maxR * 0.35, cx, cy, maxR);
            vig.addColorStop(0, 'rgba(220, 218, 209, 0)');
            vig.addColorStop(1, 'rgba(186, 182, 170, 0.36)');
            ctx.fillStyle = vig;
            ctx.fillRect(0, 0, width, height);
        }

        /**
         * Draws a razor-sharp calligraphic Sumi-e ink-brush ray:
         * soft translucent gray root -> deep black razor-sharp tip
         */
        function drawInkBrushRay(p0, p1, p2, startW, endW) {
            const steps = 22;
            const leftPts = [];
            const rightPts = [];

            for (let i = 0; i <= steps; i++) {
                const t = i / steps;
                const invT = 1 - t;

                const x = invT * invT * p0.x + 2 * invT * t * p1.x + t * t * p2.x;
                const y = invT * invT * p0.y + 2 * invT * t * p1.y + t * t * p2.y;

                const tx = 2 * invT * (p1.x - p0.x) + 2 * t * (p2.x - p1.x);
                const ty = 2 * invT * (p1.y - p0.y) + 2 * t * (p2.y - p1.y);
                const len = Math.hypot(tx, ty) || 1;
                const nx = -ty / len;
                const ny = tx / len;

                // Graceful calligraphic swell near lower-middle, tapering to razor point
                const swell = Math.sin(t * Math.PI * 0.72 + 0.25);
                const w = (startW * (1 - t) * 0.55 + startW * swell * 0.55 + endW * t) * 0.5;

                leftPts.push({ x: x + nx * w, y: y + ny * w });
                rightPts.push({ x: x - nx * w, y: y - ny * w });
            }

            ctx.beginPath();
            ctx.moveTo(leftPts[0].x, leftPts[0].y);
            for (let i = 1; i < leftPts.length; i++) ctx.lineTo(leftPts[i].x, leftPts[i].y);
            for (let i = rightPts.length - 1; i >= 0; i--) ctx.lineTo(rightPts[i].x, rightPts[i].y);
            ctx.closePath();

            const grad = ctx.createLinearGradient(p0.x, p0.y, p2.x, p2.y);
            grad.addColorStop(0, 'rgba(60, 58, 54, 0.14)');
            grad.addColorStop(0.28, 'rgba(26, 26, 24, 0.78)');
            grad.addColorStop(1, 'rgba(10, 10, 10, 0.98)');

            ctx.fillStyle = grad;
            ctx.fill();
        }

        /**
         * Draws a sleek, double-lined hollow skeletal limb/wing arch
         */
        function drawDoubleLineLimbArch(p0, p1, p2) {
            const steps = 20;
            const outerPts = [];
            const innerPts = [];

            for (let i = 0; i <= steps; i++) {
                const t = i / steps;
                const invT = 1 - t;

                const x = invT * invT * p0.x + 2 * invT * t * p1.x + t * t * p2.x;
                const y = invT * invT * p0.y + 2 * invT * t * p1.y + t * t * p2.y;

                const tx = 2 * invT * (p1.x - p0.x) + 2 * t * (p2.x - p1.x);
                const ty = 2 * invT * (p1.y - p0.y) + 2 * t * (p2.y - p1.y);
                const len = Math.hypot(tx, ty) || 1;
                const nx = -ty / len;
                const ny = tx / len;

                const halfGap = 4.4 * (1 - t * 0.76);
                outerPts.push({ x: x + nx * halfGap, y: y + ny * halfGap });
                innerPts.push({ x: x - nx * halfGap, y: y - ny * halfGap });
            }

            // Off-white hollow bone core
            ctx.beginPath();
            ctx.moveTo(outerPts[0].x, outerPts[0].y);
            for (let i = 1; i < outerPts.length; i++) ctx.lineTo(outerPts[i].x, outerPts[i].y);
            for (let i = innerPts.length - 1; i >= 0; i--) ctx.lineTo(innerPts[i].x, innerPts[i].y);
            ctx.closePath();
            ctx.fillStyle = 'rgba(238, 236, 229, 0.86)';
            ctx.fill();

            // Outer crisp ink line
            ctx.beginPath();
            ctx.moveTo(outerPts[0].x, outerPts[0].y);
            for (let i = 1; i < outerPts.length; i++) ctx.lineTo(outerPts[i].x, outerPts[i].y);
            ctx.lineWidth = 2.2;
            ctx.strokeStyle = '#161615';
            ctx.stroke();

            // Inner crisp ink line
            ctx.beginPath();
            ctx.moveTo(innerPts[0].x, innerPts[0].y);
            for (let i = 1; i < innerPts.length; i++) ctx.lineTo(innerPts[i].x, innerPts[i].y);
            ctx.lineWidth = 1.65;
            ctx.strokeStyle = '#262624';
            ctx.stroke();
        }

        /**
         * Renders the two pairs of large, graceful sweeping skeletal wings and dark triangular girdle plates
         */
        function drawSmartLimbsAndGirdles() {
            limbPairs.forEach((pair) => {
                const seg = segments[pair.segIndex];
                const prevSeg = segments[Math.max(0, pair.segIndex - 2)];
                const nextSeg = segments[Math.min(segments.length - 1, pair.segIndex + 2)];

                const baseAngle = seg.angle;
                const perpX = -Math.sin(baseAngle);
                const perpY = Math.cos(baseAngle);

                const girdleSpan = pair.isFront ? 34 : 28;

                // 1. Left & Right Large Double-Lined Skeletal Wing Arches + 7-8 Sweeping Calligraphic Feathers
                [pair.left, pair.right].forEach((sideRays, sIdx) => {
                    const side = sIdx === 0 ? -1 : 1;

                    const armStartX = seg.x + perpX * side * (girdleSpan * 0.78) - Math.cos(baseAngle) * 3;
                    const armStartY = seg.y + perpY * side * (girdleSpan * 0.78) - Math.sin(baseAngle) * 3;

                    const armReach = pair.isFront ? 148 : 114;
                    const armLag = sideRays[0].dynamicLag * 0.48;

                    const armCtrlAngle = baseAngle + side * 0.72 + armLag;
                    const armCtrlX = armStartX + Math.cos(armCtrlAngle) * (armReach * 0.56);
                    const armCtrlY = armStartY + Math.sin(armCtrlAngle) * (armReach * 0.56);

                    const armEndAngle = baseAngle + side * 1.24 + armLag;
                    const armEndX = armStartX + Math.cos(armEndAngle) * armReach;
                    const armEndY = armStartY + Math.sin(armEndAngle) * armReach;

                    drawDoubleLineLimbArch(
                        { x: armStartX, y: armStartY },
                        { x: armCtrlX, y: armCtrlY },
                        { x: armEndX, y: armEndY }
                    );

                    // Fan out 7-8 long, sleek, razor-sharp curved Sumi-e wing rays from the bone arch
                    sideRays.forEach((ray) => {
                        const armT = 1 - ray.ratio * 0.87;
                        const invT = 1 - armT;

                        const jointX = invT * invT * armStartX + 2 * invT * armT * armCtrlX + armT * armT * armEndX;
                        const jointY = invT * invT * armStartY + 2 * invT * armT * armCtrlY + armT * armT * armEndY;

                        const rootX = jointX + perpX * side * 4.2 - Math.cos(baseAngle) * 2.5;
                        const rootY = jointY + perpY * side * 4.2 - Math.sin(baseAngle) * 2.5;

                        const sweepAngle = baseAngle + Math.PI - side * (0.74 - ray.ratio * 0.34) + ray.dynamicLag;
                        const len = ray.length * (0.98 - ray.ratio * 0.25);

                        const ctrlAngle = sweepAngle - side * 0.4;
                        const ctrlX = rootX + Math.cos(ctrlAngle) * (len * 0.55);
                        const ctrlY = rootY + Math.sin(ctrlAngle) * (len * 0.55);

                        const tipAngle = sweepAngle + side * (0.3 + ray.ratio * 0.16);
                        const tipX = rootX + Math.cos(tipAngle) * len;
                        const tipY = rootY + Math.sin(tipAngle) * len;

                        drawInkBrushRay(
                            { x: rootX, y: rootY },
                            { x: ctrlX, y: ctrlY },
                            { x: tipX, y: tipY },
                            ray.thickness,
                            0.12
                        );
                    });
                });

                // 2. Dark diamond/triangular ink-wash girdle plate bridging the spine
                const frontX = prevSeg.x + Math.cos(baseAngle) * 7;
                const frontY = prevSeg.y + Math.sin(baseAngle) * 7;
                const backX = nextSeg.x - Math.cos(baseAngle) * 6;
                const backY = nextSeg.y - Math.sin(baseAngle) * 6;

                const leftTipX = seg.x - perpX * girdleSpan - Math.cos(baseAngle) * 7;
                const leftTipY = seg.y - perpY * girdleSpan - Math.sin(baseAngle) * 7;
                const rightTipX = seg.x + perpX * girdleSpan - Math.cos(baseAngle) * 7;
                const rightTipY = seg.y + perpY * girdleSpan - Math.sin(baseAngle) * 7;

                ctx.beginPath();
                ctx.moveTo(frontX, frontY);
                ctx.quadraticCurveTo(
                    seg.x + perpX * (girdleSpan * 0.44),
                    seg.y + perpY * (girdleSpan * 0.44),
                    rightTipX,
                    rightTipY
                );
                ctx.quadraticCurveTo(
                    seg.x - Math.cos(baseAngle) * 4,
                    seg.y - Math.sin(baseAngle) * 4,
                    backX,
                    backY
                );
                ctx.quadraticCurveTo(
                    seg.x - Math.cos(baseAngle) * 4,
                    seg.y - Math.sin(baseAngle) * 4,
                    leftTipX,
                    leftTipY
                );
                ctx.quadraticCurveTo(
                    seg.x - perpX * (girdleSpan * 0.44),
                    seg.y - perpY * (girdleSpan * 0.44),
                    frontX,
                    frontY
                );
                ctx.closePath();

                const plateGrad = ctx.createRadialGradient(seg.x, seg.y, 3, seg.x, seg.y, girdleSpan);
                plateGrad.addColorStop(0, '#10100f');
                plateGrad.addColorStop(0.72, '#222220');
                plateGrad.addColorStop(1, '#3d3c39');
                ctx.fillStyle = plateGrad;
                ctx.fill();
            });
        }

        /**
         * Renders the deeply serrated/notched spine (বড় ও স্পষ্ট খাঁজকাটা শরীর) with sharp backward-curving claw hooks
         * and soft ink-wash grey shading underneath
         */
        function drawSerratedSpine() {
            for (let i = segments.length - 1; i >= 1; i--) {
                const seg = segments[i];
                const t = i / (segments.length - 1);
                const angle = seg.angle;
                const perpX = -Math.sin(angle);
                const perpY = Math.cos(angle);

                // Deeper, bolder lateral claw/hook span on both left & right sides
                const hookSpan = seg.size * 1.85;
                const coreR = seg.size * 0.56;

                // Soft ink-wash grey drop-shadow underneath each spine segment for depth
                ctx.beginPath();
                ctx.ellipse(
                    seg.x - Math.cos(angle) * (seg.size * 0.25),
                    seg.y - Math.sin(angle) * (seg.size * 0.25),
                    seg.size * 1.25,
                    hookSpan * 0.88,
                    angle,
                    0,
                    Math.PI * 2
                );
                ctx.fillStyle = `rgba(60, 58, 54, ${0.14 * (1 - t * 0.5)})`;
                ctx.fill();

                // 1. Left & Right sharp backward-curving claw-like serrations (খাঁজকাটা কাঁটা)
                [-1, 1].forEach((side) => {
                    const rootX = seg.x + perpX * side * (coreR * 0.54);
                    const rootY = seg.y + perpY * side * (coreR * 0.54);

                    // Sharp backward-swept tip creating a deep, unmistakable notch between consecutive segments
                    const tipX = seg.x + perpX * side * hookSpan - Math.cos(angle) * (seg.size * 1.22);
                    const tipY = seg.y + perpY * side * hookSpan - Math.sin(angle) * (seg.size * 1.22);

                    const ctrlOutX = seg.x + perpX * side * (hookSpan * 1.04) + Math.cos(angle) * (seg.size * 0.16);
                    const ctrlOutY = seg.y + perpY * side * (hookSpan * 1.04) + Math.sin(angle) * (seg.size * 0.16);

                    const ctrlInX = seg.x + perpX * side * (hookSpan * 0.55) - Math.cos(angle) * (seg.size * 0.78);
                    const ctrlInY = seg.y + perpY * side * (hookSpan * 0.55) - Math.sin(angle) * (seg.size * 0.78);

                    // Bone highlight fill inside each serrated claw
                    ctx.beginPath();
                    ctx.moveTo(rootX + Math.cos(angle) * (seg.size * 0.32), rootY + Math.sin(angle) * (seg.size * 0.32));
                    ctx.quadraticCurveTo(ctrlOutX, ctrlOutY, tipX, tipY);
                    ctx.quadraticCurveTo(ctrlInX, ctrlInY, rootX - Math.cos(angle) * (seg.size * 0.38), rootY - Math.sin(angle) * (seg.size * 0.38));
                    ctx.closePath();

                    const hookGrad = ctx.createLinearGradient(rootX, rootY, tipX, tipY);
                    hookGrad.addColorStop(0, '#dad7ce');
                    hookGrad.addColorStop(0.62, '#eceae2');
                    hookGrad.addColorStop(1, '#8c887e');
                    ctx.fillStyle = hookGrad;
                    ctx.fill();

                    // Crisp dark ink outer contour & inner notch shadow on each serrated claw
                    ctx.beginPath();
                    ctx.moveTo(rootX + Math.cos(angle) * (seg.size * 0.32), rootY + Math.sin(angle) * (seg.size * 0.32));
                    ctx.quadraticCurveTo(ctrlOutX, ctrlOutY, tipX, tipY);
                    ctx.lineWidth = Math.max(0.95, 2.35 * (1 - t * 0.6));
                    ctx.strokeStyle = '#141413';
                    ctx.stroke();

                    ctx.beginPath();
                    ctx.moveTo(tipX, tipY);
                    ctx.quadraticCurveTo(ctrlInX, ctrlInY, rootX - Math.cos(angle) * (seg.size * 0.38), rootY - Math.sin(angle) * (seg.size * 0.38));
                    ctx.lineWidth = Math.max(0.65, 1.35 * (1 - t * 0.6));
                    ctx.strokeStyle = 'rgba(32, 32, 30, 0.78)';
                    ctx.stroke();
                });

                // 2. Central dark charcoal/black vertebral core with soft gray-white relief halo
                ctx.save();
                ctx.translate(seg.x, seg.y);
                ctx.rotate(angle);

                const vLen = seg.size * 0.88;
                const vWid = coreR * 0.98;

                // Soft bone highlight halo around central vertebra
                ctx.beginPath();
                ctx.ellipse(0, 0, vLen * 1.18, vWid * 1.24, 0, 0, Math.PI * 2);
                ctx.fillStyle = 'rgba(235, 232, 224, 0.86)';
                ctx.fill();

                // Dark charcoal/black interlocking crescent vertebra
                ctx.beginPath();
                ctx.moveTo(vLen * 1.06, 0);
                ctx.quadraticCurveTo(vLen * 0.18, vWid, -vLen * 0.94, vWid * 0.74);
                ctx.quadraticCurveTo(-vLen * 0.35, 0, -vLen * 0.94, -vWid * 0.74);
                ctx.quadraticCurveTo(vLen * 0.18, -vWid, vLen * 1.06, 0);
                ctx.closePath();

                const coreGrad = ctx.createLinearGradient(-vLen, 0, vLen, 0);
                coreGrad.addColorStop(0, '#4d4b46');
                coreGrad.addColorStop(0.45, '#1d1d1b');
                coreGrad.addColorStop(1, '#0a0a0a');
                ctx.fillStyle = coreGrad;
                ctx.fill();

                ctx.restore();
            }
        }

        /**
         * Renders the much longer, narrower, sleek lance/spearhead skull (অনেক বেশি লম্বা ও চোখা মুখ):
         * - Long, razor-sharp lance tip (#0a0a0a) extending far forward with two tiny white nostril pinholes
         * - Sleek swept-back cheek barbs
         * - Bright off-white (#eceae2) V-shaped notch at the base with a sharp black central spine overlapping it
         */
        function drawSharpHead() {
            const head = segments[0];

            ctx.save();
            ctx.translate(head.x, head.y);
            ctx.rotate(head.angle);

            // Bright off-white (#eceae2) V-shaped collar/notch at the base of the skull
            ctx.beginPath();
            ctx.moveTo(10, 0);
            ctx.quadraticCurveTo(-10, 20, -32, 23);
            ctx.quadraticCurveTo(-21, 0, -32, -23);
            ctx.quadraticCurveTo(-10, -20, 10, 0);
            ctx.closePath();
            ctx.fillStyle = '#eceae2';
            ctx.fill();

            // Main deep black (#0a0a0a) much longer, narrower, razor-sharp lance/arrowhead skull
            ctx.beginPath();
            // Elongated, razor-sharp lance snout tip extending much further forward
            ctx.moveTo(68, 0);
            // Narrow, sleek right blade edge sweeping back to swept-back cheek barb
            ctx.bezierCurveTo(44, 7.2, 12, 17.5, -26, 25.5);
            // Inner curve forming the crisp V-notch behind the skull
            ctx.quadraticCurveTo(-14, 13.5, -4, 7.8);
            ctx.quadraticCurveTo(-9, 0, -4, -7.8);
            // Left swept-back cheek barb
            ctx.quadraticCurveTo(-14, -13.5, -26, -25.5);
            // Narrow, sleek left blade edge sweeping back to the elongated lance tip
            ctx.bezierCurveTo(12, -17.5, 44, -7.2, 68, 0);
            ctx.closePath();

            ctx.fillStyle = '#0a0a0a';
            ctx.fill();

            // Sharp black central spine/spike overlapping the off-white V-notch into the neck
            ctx.beginPath();
            ctx.moveTo(6, 0);
            ctx.quadraticCurveTo(-10, 6.2, -36, 0);
            ctx.quadraticCurveTo(-10, -6.2, 6, 0);
            ctx.closePath();
            ctx.fillStyle = '#0a0a0a';
            ctx.fill();
            ctx.lineWidth = 1.6;
            ctx.strokeStyle = '#eceae2';
            ctx.stroke();

            // Two tiny white pinhole nostrils near the very sharp elongated snout tip
            ctx.fillStyle = '#f2efe7';
            ctx.beginPath();
            ctx.ellipse(51.5, -2.2, 1.85, 0.95, -0.14, 0, Math.PI * 2);
            ctx.fill();

            ctx.beginPath();
            ctx.ellipse(51.5, 2.2, 1.85, 0.95, 0.14, 0, Math.PI * 2);
            ctx.fill();

            ctx.restore();
        }

        /**
         * Tiny white circular pointer dot with thin dark outline
         */
        function drawPointerIndicator() {
            if (!pointer.visible) return;

            ctx.save();
            ctx.beginPath();
            ctx.arc(pointer.x, pointer.y, 3.2, 0, Math.PI * 2);
            ctx.fillStyle = '#ffffff';
            ctx.fill();
            ctx.lineWidth = 1;
            ctx.strokeStyle = 'rgba(20, 20, 20, 0.72)';
            ctx.stroke();
            ctx.restore();
        }

        function animate(time) {
            update(time);

            drawBackground();
            drawSerratedSpine();
            drawSmartLimbsAndGirdles();
            drawSharpHead();
            drawPointerIndicator();

            requestAnimationFrame(animate);
        }

        // Mouse & Touch Event Listeners
        function updatePointerFromEvent(clientX, clientY) {
            const rect = wrapper.getBoundingClientRect();
            pointer.x = clientX - rect.left;
            pointer.y = clientY - rect.top;
            pointer.visible = true;
            pointer.active = true;
            pointer.lastMoveTime = performance.now();
        }

        wrapper.addEventListener('mousemove', (e) => {
            updatePointerFromEvent(e.clientX, e.clientY);
        });

        wrapper.addEventListener('mousedown', (e) => {
            pointer.isDragging = true;
            updatePointerFromEvent(e.clientX, e.clientY);
        });

        window.addEventListener('mouseup', () => {
            pointer.isDragging = false;
        });

        wrapper.addEventListener('mouseleave', () => {
            pointer.visible = false;
        });

        wrapper.addEventListener('touchstart', (e) => {
            if (e.touches.length > 0) {
                pointer.isDragging = true;
                updatePointerFromEvent(e.touches[0].clientX, e.touches[0].clientY);
            }
        }, { passive: true });

        wrapper.addEventListener('touchmove', (e) => {
            if (e.touches.length > 0) {
                updatePointerFromEvent(e.touches[0].clientX, e.touches[0].clientY);
            }
        }, { passive: true });

        window.addEventListener('touchend', () => {
            pointer.isDragging = false;
        });

        window.addEventListener('resize', resize);

        window.onload = function () {
            resize();
            initCreature();
            requestAnimationFrame(animate);
        };
    </script>
</body>
</html>
