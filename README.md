# Fraunhofer Diffraction from Transmission Gratings

A 635 nm laser passes through 180 and 360 line-per-inch gratings onto a CCD camera. The notebook builds up from predictions to measurements: how the far-field pattern depends on distance, line density and orientation, calibrating a neutral-density filter wheel, and comparing the intensities of the diffraction orders with Fraunhofer theory.

![First-order separation grows linearly with grating–camera distance](figures/separation_vs_distance.png)

## How the notebook is laid out

- **Predictions:** why the pattern isn't a shadow, and why the lost phase means an object can't simply be reconstructed from its intensity pattern
- **Changing the setup:**
  - The first-order separation grows linearly with distance (R² = 0.99997)
  - The slope calibrates the camera, giving a pixel pitch of 3.4 µm
  - Doubling the line density doubles the separation (ratio 2.01)
  - Tilting the grating spreads the orders by 1/cos φ
  - Crossed gratings give a 2D lattice of spots
- **Neutral-density calibration:** the wheel's optical density, from exposure-corrected peak counts
- **Modelling:** a slit width of a ≈ d/2, estimated from the missing second order, reproduces the measured pattern
- **Order intensities, and a second look:** my first comparison disagreed with theory by a factor of ten. Re-measuring with background-subtracted, unsaturated spots shows that:
  - Four clean images give first orders at 0.39 of the centre, matching a ≈ d/2
  - One higher-order image is the outlier, pointing to a change in the setup rather than a problem with the theory

![Which slit width each measurement implies](figures/slit_width.png)

## Data

`data/` holds the camera images (16-bit TIFF, 10-bit camera, saturating at 1022 counts).

## Run it

```bash
pip install -r requirements.txt
jupyter notebook fraunhofer_diffraction.ipynb
```

## About

I'm Kaiden Spero, a physics student at the University of Glasgow. I took these measurements with lab partners in my third-year Honours lab (autumn 2026); the analysis and writing are my own. Since then I've redone the intensity analysis and added the camera calibration.
