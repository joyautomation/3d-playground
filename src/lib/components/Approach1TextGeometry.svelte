<script lang="ts">
	import { onMount } from 'svelte';
	import * as THREE from 'three';
	import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
	import * as opentype from 'opentype.js';

	// Import @fontsource CSS for font previews
	import '@fontsource/lobster';
	import '@fontsource/permanent-marker';
	import '@fontsource/pacifico';
	import '@fontsource/mochiy-pop-one';
	import '@fontsource/creepster';
	import '@fontsource/dancing-script';
	import '@fontsource/roboto';
	import '@fontsource/bangers';

	let container: HTMLDivElement;
	let text = $state('something');
	let selectedFont = $state('Pacifico');
	let isOrthographic = $state(false);
	let currentView = $state('perspective');
	let updateCallback: (() => void) | null = null;
	let setCameraViewCallback: ((view: string) => void) | null = null;

	// Available fonts with their WOFF file paths
	const fonts: Record<string, { path: string; family: string }> = {
		Lobster: { path: '/fonts/lobster.woff', family: 'Lobster' },
		'Permanent Marker': { path: '/fonts/permanent-marker.woff', family: 'Permanent Marker' },
		Pacifico: { path: '/fonts/pacifico.woff', family: 'Pacifico' },
		'Mochi Pop One': { path: '/fonts/mochiy-pop-one.woff', family: 'Mochiy Pop One' },
		Creepster: { path: '/fonts/creepster.woff', family: 'Creepster' },
		'Dancing Script': { path: '/fonts/dancing-script.woff', family: 'Dancing Script' },
		Roboto: { path: '/fonts/roboto.woff', family: 'Roboto' },
		Bangers: { path: '/fonts/bangers.woff', family: 'Bangers' }
	};

	// Handle text input changes
	function handleTextInput(event: Event) {
		const newText = (event.target as HTMLInputElement).value;
		text = newText;
		if (updateCallback) {
			updateCallback();
		}
	}

	// Handle font selection changes
	function handleFontChange(event: Event) {
		const fontName = (event.target as HTMLSelectElement).value;
		selectedFont = fontName;
		if (updateCallback) {
			updateCallback();
		}
	}

	onMount(() => {
		// Scene setup
		const scene = new THREE.Scene();
		scene.background = new THREE.Color(0x222222);

		const aspect = container.clientWidth / container.clientHeight;
		const frustumSize = 4;

		// Perspective Camera
		const perspectiveCamera = new THREE.PerspectiveCamera(75, aspect, 0.1, 1000);
		perspectiveCamera.position.set(0, 0, 5);

		// Orthographic Camera
		const orthographicCamera = new THREE.OrthographicCamera(
			(-frustumSize * aspect) / 2,
			(frustumSize * aspect) / 2,
			frustumSize / 2,
			-frustumSize / 2,
			0.1,
			1000
		);
		orthographicCamera.position.set(0, 0, 5);

		let activeCamera: THREE.PerspectiveCamera | THREE.OrthographicCamera = perspectiveCamera;

		// Renderer
		const renderer = new THREE.WebGLRenderer({ antialias: true });
		renderer.setSize(container.clientWidth, container.clientHeight);
		container.appendChild(renderer.domElement);

		// Controls
		let controls = new OrbitControls(activeCamera, renderer.domElement);
		controls.enableDamping = true;

		// Camera view function
		function setCameraView(view: string) {
			const distance = 5;
			currentView = view;

			// Determine if switching to orthographic
			const useOrtho = view !== 'perspective';
			isOrthographic = useOrtho;

			// Switch camera
			const wasOrtho = activeCamera === orthographicCamera;
			if (useOrtho && !wasOrtho) {
				activeCamera = orthographicCamera;
				controls.dispose();
				controls = new OrbitControls(activeCamera, renderer.domElement);
				controls.enableDamping = true;
			} else if (!useOrtho && wasOrtho) {
				activeCamera = perspectiveCamera;
				controls.dispose();
				controls = new OrbitControls(activeCamera, renderer.domElement);
				controls.enableDamping = true;
			}

			// Set camera position based on view
			switch (view) {
				case 'front':
					activeCamera.position.set(0, 0, distance);
					activeCamera.up.set(0, 1, 0);
					break;
				case 'back':
					activeCamera.position.set(0, 0, -distance);
					activeCamera.up.set(0, 1, 0);
					break;
				case 'top':
					activeCamera.position.set(0, distance, 0);
					activeCamera.up.set(0, 0, -1);
					break;
				case 'bottom':
					activeCamera.position.set(0, -distance, 0);
					activeCamera.up.set(0, 0, 1);
					break;
				case 'left':
					activeCamera.position.set(-distance, 0, 0);
					activeCamera.up.set(0, 1, 0);
					break;
				case 'right':
					activeCamera.position.set(distance, 0, 0);
					activeCamera.up.set(0, 1, 0);
					break;
				case 'perspective':
				default:
					activeCamera.position.set(0, 0, distance);
					activeCamera.up.set(0, 1, 0);
					break;
			}

			controls.target.set(0, 0, 0);
			controls.update();
		}

		// Expose camera view function
		setCameraViewCallback = setCameraView;

		// Lighting
		const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
		scene.add(ambientLight);

		const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
		directionalLight.position.set(5, 5, 5);
		scene.add(directionalLight);

		let textGroup: THREE.Group | null = null;
		let nameplateMesh: THREE.Mesh | null = null;
		let currentFont: opentypejs.Font | null = null;
		let loadedFontName: string | null = null;

		// Depth parameters (text is half the base depth)
		const baseDepth = 0.4;
		const textDepth = baseDepth / 2;

		async function loadFont(fontName: string): Promise<opentypejs.Font | null> {
			if (loadedFontName === fontName && currentFont) {
				return currentFont;
			}

			const fontConfig = fonts[fontName];
			if (!fontConfig) return null;

			try {
				const response = await fetch(fontConfig.path);
				const buffer = await response.arrayBuffer();
				currentFont = opentype.parse(buffer);
				loadedFontName = fontName;
				return currentFont;
			} catch (error) {
				console.error('Failed to load font:', error);
				return null;
			}
		}

		// Helper to compute shape bounding box
		function getShapeBounds(shape: THREE.Shape): { minX: number; maxX: number; minY: number; maxY: number; centerX: number; centerY: number } {
			const points = shape.getPoints();
			let minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity;
			for (const p of points) {
				minX = Math.min(minX, p.x);
				maxX = Math.max(maxX, p.x);
				minY = Math.min(minY, p.y);
				maxY = Math.max(maxY, p.y);
			}
			return { minX, maxX, minY, maxY, centerX: (minX + maxX) / 2, centerY: (minY + maxY) / 2 };
		}

		// Result type for text geometry creation
		type TextGeometryResult = {
			geometry: THREE.ExtrudeGeometry;
			supports: Array<{ dotBottom: THREE.Vector2; stemTop: THREE.Vector2; width: number }>;
		} | null;

		function createTextGeometry(
			font: opentypejs.Font,
			textString: string,
			fontSize: number
		): TextGeometryResult {
			if (!textString) return null;

			// Get the full path for the text (handles kerning automatically)
			const path = font.getPath(textString, 0, 0, fontSize);

			// Collect all subpaths (each closed contour becomes a subpath)
			const subpaths: THREE.Path[] = [];
			let currentPath: THREE.Path | null = null;

			for (const cmd of path.commands) {
				if (cmd.type === 'M') {
					currentPath = new THREE.Path();
					currentPath.moveTo(cmd.x!, -cmd.y!);
					subpaths.push(currentPath);
				} else if (cmd.type === 'L' && currentPath) {
					currentPath.lineTo(cmd.x!, -cmd.y!);
				} else if (cmd.type === 'C' && currentPath) {
					currentPath.bezierCurveTo(cmd.x1!, -cmd.y1!, cmd.x2!, -cmd.y2!, cmd.x!, -cmd.y!);
				} else if (cmd.type === 'Q' && currentPath) {
					currentPath.quadraticCurveTo(cmd.x1!, -cmd.y1!, cmd.x!, -cmd.y!);
				} else if (cmd.type === 'Z' && currentPath) {
					currentPath.closePath();
				}
			}

			if (subpaths.length === 0) return null;

			// Use Three.js ShapeUtils to determine which paths are holes
			// Sort by area (largest first = outer shapes)
			const pathsWithArea = subpaths.map((p) => {
				const points = p.getPoints();
				const area = THREE.ShapeUtils.area(points);
				return { path: p, area: Math.abs(area), isClockwise: area < 0 };
			});

			// Sort by area descending (outer shapes are larger)
			pathsWithArea.sort((a, b) => b.area - a.area);

			// Build shapes: outer paths contain inner paths as holes
			const shapes: THREE.Shape[] = [];
			const usedAsHole = new Set<number>();

			for (let i = 0; i < pathsWithArea.length; i++) {
				if (usedAsHole.has(i)) continue;

				const outer = pathsWithArea[i];
				// In our coordinate system (Y flipped), clockwise = outer shape
				if (!outer.isClockwise) continue;

				const shape = new THREE.Shape(outer.path.getPoints());

				// Find holes for this shape
				const outerPoints = outer.path.getPoints();
				for (let j = i + 1; j < pathsWithArea.length; j++) {
					if (usedAsHole.has(j)) continue;

					const inner = pathsWithArea[j];
					// Counter-clockwise = hole
					if (inner.isClockwise) continue;

					// Check if inner is inside outer
					const innerPoints = inner.path.getPoints();
					if (innerPoints.length > 0 && isPointInShape(innerPoints[0], outerPoints)) {
						shape.holes.push(inner.path);
						usedAsHole.add(j);
					}
				}

				shapes.push(shape);
			}

			// Helper function to check if point is inside shape
			function isPointInShape(point: THREE.Vector2, shapePoints: THREE.Vector2[]): boolean {
				let inside = false;
				for (let i = 0, j = shapePoints.length - 1; i < shapePoints.length; j = i++) {
					const xi = shapePoints[i].x,
						yi = shapePoints[i].y;
					const xj = shapePoints[j].x,
						yj = shapePoints[j].y;
					if (
						yi > point.y !== yj > point.y &&
						point.x < ((xj - xi) * (point.y - yi)) / (yj - yi) + xi
					) {
						inside = !inside;
					}
				}
				return inside;
			}

			if (shapes.length === 0) return null;

			// Get character positions from opentype.js to constrain dot-to-stem search
			// This ensures we only look for stems within the same letter as the dot
			const charBounds: Array<{ char: string; minX: number; maxX: number }> = [];
			let xPos = 0;
			for (let ci = 0; ci < textString.length; ci++) {
				const char = textString[ci];
				const glyph = font.charToGlyph(char);
				const advance = (glyph.advanceWidth || 0) * (fontSize / font.unitsPerEm);

				// Get kerning with previous character
				if (ci > 0) {
					const prevChar = textString[ci - 1];
					const kerning = font.getKerningValue(font.charToGlyph(prevChar), glyph);
					xPos += kerning * (fontSize / font.unitsPerEm);
				}

				charBounds.push({
					char,
					minX: xPos,
					maxX: xPos + advance
				});
				xPos += advance;
			}

			// Detect floating dots and find their supports
			const supports: Array<{ dotBottom: THREE.Vector2; stemTop: THREE.Vector2; width: number }> = [];
			const shapeBounds = shapes.map(s => ({ shape: s, bounds: getShapeBounds(s) }));
			type ShapeBoundsItem = { shape: THREE.Shape; bounds: ReturnType<typeof getShapeBounds> };

			// Calculate average shape area to identify "small" shapes (dots)
			const areas = shapeBounds.map(sb => {
				const b = sb.bounds;
				return (b.maxX - b.minX) * (b.maxY - b.minY);
			});
			const avgArea = areas.reduce((a, b) => a + b, 0) / areas.length;
			// Use a more permissive threshold - dots can vary in size across fonts
			const dotThreshold = avgArea * 0.25;

			for (let i = 0; i < shapeBounds.length; i++) {
				const dot: ShapeBoundsItem = shapeBounds[i];
				const dotArea = areas[i];

				// Skip if not a small shape (potential dot)
				if (dotArea > dotThreshold) continue;

				const dotCenterX = dot.bounds.centerX;
				const dotCenterY = dot.bounds.centerY;
				const dotBottom = dot.bounds.minY;
				const dotWidth = dot.bounds.maxX - dot.bounds.minX;
				const dotHeight = dot.bounds.maxY - dot.bounds.minY;

				// Find which character this dot belongs to based on X position
				let charMinX = -Infinity;
				let charMaxX = Infinity;
				for (const cb of charBounds) {
					if (dotCenterX >= cb.minX && dotCenterX <= cb.maxX) {
						charMinX = cb.minX;
						charMaxX = cb.maxX;
						console.log(`Dot at x=${dotCenterX.toFixed(1)} belongs to '${cb.char}' (${cb.minX.toFixed(1)} - ${cb.maxX.toFixed(1)})`);
						break;
					}
				}

				// Collect points from other shapes, but ONLY within this character's X bounds
				const allOtherPoints: { x: number; y: number }[] = [];
				for (let j = 0; j < shapes.length; j++) {
					if (j === i) continue;
					const otherShape = shapes[j];
					const points = otherShape.getPoints(100);
					for (const pt of points) {
						// Only consider points below the dot AND within the character's X bounds
						if (pt.y < dotBottom && pt.x >= charMinX && pt.x <= charMaxX) {
							allOtherPoints.push({ x: pt.x, y: pt.y });
						}
					}
				}

				console.log(`Found ${allOtherPoints.length} candidate stem points within character bounds`);

				// Find the center of the stem top by finding left and right edges
				let stemTopPoint: { x: number; y: number } | null = null;
				const maxVerticalDist = Math.max(dotHeight * 6, dotWidth * 6);

				// First pass: find the highest Y
				let globalHighestY = -Infinity;
				for (const pt of allOtherPoints) {
					if (dotBottom - pt.y <= maxVerticalDist && pt.y > globalHighestY) {
						globalHighestY = pt.y;
					}
				}

				// Second pass: collect all points near the top to find stem edges
				const topThreshold = globalHighestY - (dotBottom - globalHighestY) * 0.15;
				const topPoints: { x: number; y: number }[] = [];

				for (const pt of allOtherPoints) {
					if (pt.y < topThreshold) continue;
					if (dotBottom - pt.y > maxVerticalDist) continue;
					topPoints.push(pt);
				}

				if (topPoints.length > 0) {
					// Find the leftmost and rightmost X among top points
					let minX = Infinity;
					let maxX = -Infinity;
					let avgY = 0;

					for (const pt of topPoints) {
						minX = Math.min(minX, pt.x);
						maxX = Math.max(maxX, pt.x);
						avgY += pt.y;
					}
					avgY /= topPoints.length;

					// Center the stem connection between the two edges
					const centerX = (minX + maxX) / 2;
					const stemWidth = maxX - minX;

					// Support width is the smaller of dot width or stem width
					const supportWidth = Math.min(dotWidth, stemWidth);

					const dirX = centerX - dotCenterX;
					const dirY = avgY - dotCenterY;
					const dirLen = Math.sqrt(dirX * dirX + dirY * dirY);
					const normX = dirX / dirLen;
					const normY = dirY / dirLen;

					const dotRadius = Math.min(dotWidth, dotHeight) / 2;

					// Connection points with generous overlap into geometry
					const dotConnectionX = dotCenterX + normX * dotRadius * 0.5;
					const dotConnectionY = dotCenterY + normY * dotRadius * 0.5;
					// Generous overlap into stem (50% of stem width)
					const overlapAmount = stemWidth * 0.5;
					const stemConnectionX = centerX + normX * overlapAmount;
					const stemConnectionY = avgY + normY * overlapAmount;

					supports.push({
						dotBottom: new THREE.Vector2(dotConnectionX, dotConnectionY),
						stemTop: new THREE.Vector2(stemConnectionX, stemConnectionY),
						width: supportWidth
					});

					console.log('Support created:', { supportWidth: supportWidth.toFixed(1), stemWidth: stemWidth.toFixed(1), dotWidth: dotWidth.toFixed(1) });
				}
			}

			// Extrude settings
			const extrudeSettings = {
				depth: textDepth,
				bevelEnabled: false,
				curveSegments: 12
			};

			return {
				geometry: new THREE.ExtrudeGeometry(shapes, extrudeSettings),
				supports
			};
		}

		async function updateScene() {
			// Remove old meshes
			if (textGroup) {
				scene.remove(textGroup);
				textGroup = null;
			}
			if (nameplateMesh) {
				scene.remove(nameplateMesh);
				nameplateMesh = null;
			}

			if (!text) return;

			const font = await loadFont(selectedFont);
			if (!font) return;

			// Create text geometry
			const fontSize = 80;
			const textResult = createTextGeometry(font, text, fontSize);
			if (!textResult) return;

			const { geometry: textGeometry, supports } = textResult;

			// Scale and center the text
			const scaleFactor = 0.01;
			textGeometry.scale(scaleFactor, scaleFactor, 1);

			textGeometry.computeBoundingBox();
			const bbox = textGeometry.boundingBox!;
			const centerX = -0.5 * (bbox.max.x - bbox.min.x);
			const centerY = -0.5 * (bbox.max.y - bbox.min.y);
			// Center in X and Y only, Z stays at 0 (back face at z=0, front at z=textDepth)
			textGeometry.translate(centerX, centerY, 0);

			// Recompute bounding box after centering
			textGeometry.computeBoundingBox();
			const centeredBbox = textGeometry.boundingBox!;

			// Create text mesh
			const textMaterial = new THREE.MeshStandardMaterial({
				color: 0x4488ff,
				metalness: 0.3,
				roughness: 0.4
			});

			textGroup = new THREE.Group();
			const textMesh = new THREE.Mesh(textGeometry, textMaterial);
			textGroup.add(textMesh);

			// Create support meshes for floating dots (like on 'i')
			const supportDepth = textDepth / 2;

			console.log(`Creating ${supports.length} support(s)`);
			for (const support of supports) {
				// Scale support coordinates and width to match text
				const dotX = support.dotBottom.x * scaleFactor + centerX;
				const dotY = support.dotBottom.y * scaleFactor + centerY;
				const stemX = support.stemTop.x * scaleFactor + centerX;
				const stemY = support.stemTop.y * scaleFactor + centerY;
				const supportWidth = support.width * scaleFactor;

				// Calculate perpendicular direction for support width
				const dx = stemX - dotX;
				const dy = stemY - dotY;
				const length = Math.sqrt(dx * dx + dy * dy);

				// Perpendicular unit vector (rotated 90 degrees)
				const perpX = (-dy / length) * (supportWidth / 2);
				const perpY = (dx / length) * (supportWidth / 2);

				// Create support shape as a quadrilateral connecting dot to stem
				// Winding order: counter-clockwise for THREE.Shape
				const supportShape = new THREE.Shape();
				supportShape.moveTo(dotX - perpX, dotY - perpY);   // Start at dot left
				supportShape.lineTo(stemX - perpX, stemY - perpY); // Go to stem left
				supportShape.lineTo(stemX + perpX, stemY + perpY); // Go to stem right
				supportShape.lineTo(dotX + perpX, dotY + perpY);   // Go to dot right
				supportShape.closePath();

				const supportGeometry = new THREE.ExtrudeGeometry(supportShape, {
					depth: supportDepth,
					bevelEnabled: false
				});

				const supportMesh = new THREE.Mesh(supportGeometry, textMaterial);
				textGroup.add(supportMesh);
			}

			scene.add(textGroup);

			// Base parameters
			const basePadding = 0.2; // ~3mm padding on left/right
			const baseBottomThickness = 0.1; // 6.35mm minimum thickness below deepest letter
			const baseOverlap = 0.01; // Overlap into text geometry for 3D printing
			const sampleResolution = 0.02;

			// Extract vertices for bottom contour
			const positionAttribute = textGeometry.getAttribute('position');
			const vertices: { x: number; y: number; z: number }[] = [];

			for (let i = 0; i < positionAttribute.count; i++) {
				vertices.push({
					x: positionAttribute.getX(i),
					y: positionAttribute.getY(i),
					z: positionAttribute.getZ(i)
				});
			}

			// Only use back-face vertices (z near 0) for bottom contour
			const frontVertices = vertices.filter((v) => v.z < 0.05);

			// For each X position, find the LOWEST vertex
			const startX = centeredBbox.min.x - basePadding;
			const endX = centeredBbox.max.x + basePadding;
			const bottomProfile: { x: number; y: number; hasGeometry: boolean }[] = [];

			for (let x = startX; x <= endX; x += sampleResolution) {
				const tolerance = sampleResolution * 2;
				const nearbyVertices = frontVertices.filter((v) => Math.abs(v.x - x) < tolerance);

				if (nearbyVertices.length > 0) {
					const minY = Math.min(...nearbyVertices.map((v) => v.y));
					// Add overlap to raise base into text geometry for 3D printing
					bottomProfile.push({ x, y: minY + baseOverlap, hasGeometry: true });
				} else {
					bottomProfile.push({ x, y: 0, hasGeometry: false });
				}
			}

			// Interpolate gaps and cap at baseline
			// The original baseline (y=0 before centering) moved to centerY after translation
			// We want the base to cap just below where most letters sit (the baseline)
			const baselineY = centerY;
			const maxBaseHeight = baselineY + 0.02;

			for (let i = 0; i < bottomProfile.length; i++) {
				if (!bottomProfile[i].hasGeometry) {
					let leftY = maxBaseHeight;
					let rightY = maxBaseHeight;

					for (let j = i - 1; j >= 0; j--) {
						if (bottomProfile[j].hasGeometry) {
							leftY = bottomProfile[j].y;
							break;
						}
					}
					for (let j = i + 1; j < bottomProfile.length; j++) {
						if (bottomProfile[j].hasGeometry) {
							rightY = bottomProfile[j].y;
							break;
						}
					}

					bottomProfile[i].y = Math.min(Math.max(leftY, rightY), maxBaseHeight);
				}
			}

			// Cap all points at maxBaseHeight
			for (let i = 0; i < bottomProfile.length; i++) {
				if (bottomProfile[i].y > maxBaseHeight) {
					bottomProfile[i].y = maxBaseHeight;
				}
			}

			// Apply smoothing
			const smoothedProfile: { x: number; y: number }[] = [];
			const smoothWindow = 3;
			for (let i = 0; i < bottomProfile.length; i++) {
				let sumY = 0;
				let count = 0;
				for (
					let j = Math.max(0, i - smoothWindow);
					j <= Math.min(bottomProfile.length - 1, i + smoothWindow);
					j++
				) {
					sumY += bottomProfile[j].y;
					count++;
				}
				smoothedProfile.push({ x: bottomProfile[i].x, y: sumY / count });
			}

			// Create the base shape with rounded corners
			const absoluteMinY = Math.min(...smoothedProfile.map((p) => p.y));
			const baseShape = new THREE.Shape();
			const baseBottom = absoluteMinY - baseBottomThickness;
			const curveWidth = 0.04; // Radius for rounded corners

			const leftX = smoothedProfile[0].x;
			const rightX = smoothedProfile[smoothedProfile.length - 1].x;
			const topLeftY = smoothedProfile[0].y;
			const topRightY = smoothedProfile[smoothedProfile.length - 1].y;

			// Find the contour indices where curves transition (at curveWidth from edges)
			let rightCurveIndex = smoothedProfile.length - 1;
			for (let i = smoothedProfile.length - 1; i >= 0; i--) {
				if (smoothedProfile[i].x <= rightX - curveWidth) {
					rightCurveIndex = i;
					break;
				}
			}
			let leftCurveIndex = 0;
			for (let i = 0; i < smoothedProfile.length; i++) {
				if (smoothedProfile[i].x >= leftX + curveWidth) {
					leftCurveIndex = i;
					break;
				}
			}

			const rightCurveY = smoothedProfile[rightCurveIndex].y;
			const leftCurveY = smoothedProfile[leftCurveIndex].y;

			// Start at bottom-left corner (after curve)
			baseShape.moveTo(leftX + curveWidth, baseBottom);

			// Bottom edge to bottom-right corner
			baseShape.lineTo(rightX - curveWidth, baseBottom);

			// Bottom-right corner curve (curve up)
			baseShape.quadraticCurveTo(rightX, baseBottom, rightX, baseBottom + curveWidth);

			// Right edge going up to top-right corner
			baseShape.lineTo(rightX, topRightY - curveWidth);

			// Top-right corner curve (curve left into contour)
			baseShape.quadraticCurveTo(rightX, topRightY, rightX - curveWidth, rightCurveY);

			// Follow the contour in reverse (from rightCurveIndex to leftCurveIndex)
			for (let i = rightCurveIndex; i >= leftCurveIndex; i--) {
				baseShape.lineTo(smoothedProfile[i].x, smoothedProfile[i].y);
			}

			// Top-left corner curve (curve down from contour)
			baseShape.quadraticCurveTo(leftX, leftCurveY, leftX, leftCurveY - curveWidth);

			// Left edge going down to bottom-left corner
			baseShape.lineTo(leftX, baseBottom + curveWidth);

			// Bottom-left corner curve (curve right back to start)
			baseShape.quadraticCurveTo(leftX, baseBottom, leftX + curveWidth, baseBottom);

			baseShape.closePath();

			const baseExtrudeSettings = {
				depth: baseDepth,
				bevelEnabled: false // Perpendicular side walls
			};

			const baseGeometry = new THREE.ExtrudeGeometry(baseShape, baseExtrudeSettings);
			const baseMaterial = new THREE.MeshStandardMaterial({
				color: 0x8b4513,
				metalness: 0.2,
				roughness: 0.8
			});

			nameplateMesh = new THREE.Mesh(baseGeometry, baseMaterial);
			// Both text and base have back faces at z=0
			// Text extends to z=textDepth (0.2), base extends to z=baseDepth (0.4)
			// Base protrudes forward past text by textDepth (flush at back)
			scene.add(nameplateMesh);
		}

		// Initial render
		updateScene();

		// Set up callback for reactive updates
		updateCallback = updateScene;

		// Animation loop
		function animate() {
			requestAnimationFrame(animate);
			controls.update();
			renderer.render(scene, activeCamera);
		}
		animate();

		// Handle resize
		function handleResize() {
			const newAspect = container.clientWidth / container.clientHeight;

			// Update perspective camera
			perspectiveCamera.aspect = newAspect;
			perspectiveCamera.updateProjectionMatrix();

			// Update orthographic camera
			orthographicCamera.left = (-frustumSize * newAspect) / 2;
			orthographicCamera.right = (frustumSize * newAspect) / 2;
			orthographicCamera.top = frustumSize / 2;
			orthographicCamera.bottom = -frustumSize / 2;
			orthographicCamera.updateProjectionMatrix();

			renderer.setSize(container.clientWidth, container.clientHeight);
		}
		window.addEventListener('resize', handleResize);

		// Cleanup
		return () => {
			updateCallback = null;
			setCameraViewCallback = null;
			window.removeEventListener('resize', handleResize);
			renderer.dispose();
			controls.dispose();
		};
	});
</script>

<div class="wrapper">
	<div class="controls">
		<h3>3D Nameplate Generator</h3>
		<p class="description">
			Uses opentype.js with @fontsource fonts. Automatic kerning and dynamic text generation.
		</p>
		<div class="input-group">
			<label for="text1">Text:</label>
			<input
				id="text1"
				type="text"
				value={text}
				oninput={handleTextInput}
				maxlength="20"
				style="font-family: {fonts[selectedFont]?.family || 'sans-serif'}"
			/>
		</div>
		<div class="input-group">
			<label for="font1">Font:</label>
			<select id="font1" value={selectedFont} onchange={handleFontChange}>
				{#each Object.keys(fonts) as fontName (fontName)}
					<option value={fontName} style="font-family: {fonts[fontName].family}">{fontName}</option>
				{/each}
			</select>
		</div>

		<div class="view-controls">
			<span class="view-label">Camera View:</span>
			<div class="view-buttons">
				<button
					class:active={currentView === 'perspective'}
					onclick={() => setCameraViewCallback?.('perspective')}
				>
					3D
				</button>
				<button
					class:active={currentView === 'front'}
					onclick={() => setCameraViewCallback?.('front')}
				>
					Front
				</button>
				<button
					class:active={currentView === 'back'}
					onclick={() => setCameraViewCallback?.('back')}
				>
					Back
				</button>
				<button class:active={currentView === 'top'} onclick={() => setCameraViewCallback?.('top')}>
					Top
				</button>
				<button
					class:active={currentView === 'left'}
					onclick={() => setCameraViewCallback?.('left')}
				>
					Left
				</button>
				<button
					class:active={currentView === 'right'}
					onclick={() => setCameraViewCallback?.('right')}
				>
					Right
				</button>
			</div>
			<p class="view-hint">{isOrthographic ? 'Orthographic' : 'Perspective'}</p>
		</div>
	</div>
	<div class="viewport" bind:this={container}></div>
</div>

<style>
	.wrapper {
		display: flex;
		gap: 1rem;
		height: 600px;
		border: 1px solid #444;
		border-radius: 8px;
		overflow: hidden;
		background: #1a1a1a;
	}

	.controls {
		flex: 0 0 300px;
		padding: 1.5rem;
		background: #2a2a2a;
		overflow-y: auto;
	}

	.viewport {
		flex: 1;
		position: relative;
	}

	h3 {
		margin: 0 0 0.5rem 0;
		color: #4488ff;
		font-size: 1.2rem;
	}

	.description {
		margin: 0 0 1rem 0;
		color: #aaa;
		font-size: 0.9rem;
		line-height: 1.4;
	}

	.input-group {
		margin-bottom: 1rem;
	}

	label {
		display: block;
		margin-bottom: 0.5rem;
		color: #ddd;
		font-weight: 500;
	}

	input,
	select {
		width: 100%;
		padding: 0.5rem;
		background: #1a1a1a;
		border: 1px solid #444;
		border-radius: 4px;
		color: #fff;
		font-size: 1rem;
	}

	input:focus,
	select:focus {
		outline: none;
		border-color: #4488ff;
	}

	select {
		cursor: pointer;
	}

	option {
		background: #1a1a1a;
		color: #fff;
	}

	.view-controls {
		margin-top: 1.5rem;
		padding-top: 1rem;
		border-top: 1px solid #444;
	}

	.view-label {
		display: block;
		margin-bottom: 0.5rem;
		color: #ddd;
		font-weight: 500;
	}

	.view-buttons {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 0.5rem;
	}

	.view-buttons button {
		padding: 0.5rem;
		background: #1a1a1a;
		border: 1px solid #444;
		border-radius: 4px;
		color: #ccc;
		font-size: 0.85rem;
		cursor: pointer;
		transition: all 0.15s ease;
	}

	.view-buttons button:hover {
		background: #333;
		border-color: #666;
		color: #fff;
	}

	.view-buttons button.active {
		background: #4488ff;
		border-color: #4488ff;
		color: #fff;
	}

	.view-hint {
		margin: 0.5rem 0 0 0;
		font-size: 0.75rem;
		color: #888;
		text-align: center;
	}
</style>
