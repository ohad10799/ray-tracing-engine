# Ray Tracing Engine

A 3D rendering engine written in Java, without a 3D graphics library.
It follows rays of light through a scene of geometric shapes and calculates the color of every pixel.

Course project (Mini-Project in Software Engineering, Lev Academic Center, 2024) by Ohad Kahlon and Meir Revivo. Final grade: 97.

| Without depth of field | With depth of field |
|---|---|
| ![Sphere pyramid, everything in focus](images/pyramidOfSpheres_No_DoF.png) | ![Sphere pyramid, blurred background](images/pyramidOfSpheres_DoF.png) |

## Features

- **Shapes:** spheres, planes, triangles, convex polygons, tubes and cylinders
- **Lights:** ambient, directional, point and spot lights
- **Materials:** diffuse and specular shading (Phong model), reflection and transparency
- **Shadows**, including partial shadows behind transparent objects
- **Depth of field:** averages 10 random rays per pixel through a simulated lens opening
- **Speedups:** multithreading and a bounding volume hierarchy (BVH)

| Reflections | 200 trees |
|---|---|
| ![Two spheres reflected in mirrors](images/reflectionTwoSpheresMirrored.png) | ![Forest of 200 trees](images/BVHTestWithManyTrees.png) |

## Performance

Render time of the forest scene above (200 trees, about 2,200 shapes, 800x800 pixels), as measured for the project report:

| Configuration | Time | Speedup |
|---|---|---|
| Single thread | 7 min 22 sec | 1x |
| Multithreading | 2 min 33 sec | about 3x |
| Multithreading + BVH | 14 sec | about 31x |

Times and speedup depend on the machine and the image size.

- **Multithreading:** each pixel is independent of the others, so pixels can be calculated in parallel.
- **BVH:** without it, every ray is tested against every shape. `CBR` wraps groups of shapes in boxes, arranged as a binary tree. If a ray misses a box, everything inside it is skipped.

## How it works

1. `Camera` sends a ray through each pixel.
2. The geometries return the points where the ray hits them, and the closest one is used.
3. `SimpleRayTracer` calculates the light at that point: it sends a ray towards each light source to check for shadows, then applies the material's diffuse and specular shading.
4. For reflective or transparent materials it follows new rays recursively, up to 10 levels or until their effect is negligible.
5. `ImageWriter` saves the result as a PNG in `images/`.

## Project structure

```
src/primitives/   points, vectors, rays, colors, materials
src/geometries/   shapes, ray intersections and the BVH (CBR.java)
src/lighting/     light sources
src/renderer/     camera, ray tracer, image output, thread management
src/scene/        scene description
unittests/        JUnit 5 tests, including the scenes that produce the images
```

## Running

You need JDK 17 or later. In IntelliJ IDEA:

1. Open the project and mark `src` as **Sources Root** and `unittests` as **Test Sources Root**.
2. Add the `lib` folder as a library.
3. Run any test in `unittests/renderer`. The image is saved to `images/`.

A minimal scene:

```java
Scene scene = new Scene("demo").setAmbientLight(new AmbientLight(new Color(30, 30, 30), 1));

scene.geometries.add(new Sphere(50, new Point(0, 0, -100))
        .setEmission(new Color(0, 0, 150))
        .setMaterial(new Material().setkD(0.5).setkS(0.5).setShininess(100)));
scene.lights.add(new DirectionalLight(new Color(200, 200, 200), new Vector(1, -1, -1)));

Camera.getBuilder()
        .setLocation(Point.ZERO)
        .setDirection(new Vector(0, 0, -1), new Vector(0, 1, 0))
        .setVpSize(200, 200)
        .setVpDistance(100)
        .setMultithreading(-2)   // choose the number of threads automatically
        .setRayTracer(new SimpleRayTracer(scene))
        .setImageWriter(new ImageWriter("demo", 500, 500))
        .build()
        .renderImage()
        .writeToImage();
```

## Credits

The course staff (Dan Zilberstein) provided some of the base classes and test scenes, including `Color`, `Double3`, `Util`, `ImageWriter` and `PixelManager`.
