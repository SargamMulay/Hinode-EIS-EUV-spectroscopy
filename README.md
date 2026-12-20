# Hinode/EIS Python Tutorial: Solar EUV Spectral Data Analysis

This repository contains a Python tutorial to analyse spectral data from the
**EUV Imaging Spectrometer (EIS)** onboard the **Hinode** satellite. It demonstrates how to access, read and analyse EIS Level-1 HDF5 spectral data using 
[EISPAC](https://eispac.readthedocs.io/), NumPy and Matplotlib packages.

The tutorial was developed for the Undergraduate Astronomy Honours Laboratory project by **Dr. Sargam Mulay**, University of Glasgow, UK.

## The following tasks covered in this tutorial

- Background on the Hinode mission, the EIS instrument characteristics and its observing modes
- How to download EIS Level-1 HDF5 files (`.head.h5` and `.data.h5`)
- Reading EIS header and spectral window information using EISPAC (`eispac.read_wininfo`)
- Finding the spectral window that contains a chosen line (Fe XII 186.88 Å)
- Reading a data cube with `eispac.read_cube` and exploring its metadata,
  wavelength array, intensity units and uncertainties
- Plotting spectral images in pixel and arcsecond coordinates
- Plotting a spectrum at a single pixel and an averaged spectrum over a bright region
- Applying the radiometric calibration  to spectral intensities to convert photon counts to erg cm⁻² s⁻¹ sr⁻¹

## Repository layout

```
hinode-eis-euv-spectroscopy/
├── README.md
├── LICENSE
├── requirements.txt
├── notebooks/
│   └── Hinode_EIS_Python_tutorial.ipynb
    └── Astronomy_Lab_tasks.ipynb
├── images/        figures shown in the notebook
└── data/          put the downloaded EIS files here (not stored on GitHub)
└── slides/        slides
```

## Getting started

### 1. Get the code

Download this repository with the green **Code → Download ZIP** button on GitHub, or clone it:

```bash
git clone https://github.com/SargamMulay/hinode-eis-euv-spectroscopy.git
cd hinode-eis-euv-spectroscopy
```

### 2. Install the Python packages

Python 3.9 or newer is required (the notebook was tested with Python 3.12).
Using a fresh environment is recommended:

```bash
# with conda
conda create -n eis python=3.12
conda activate eis
pip install -r requirements.txt

# or with venv
python -m venv eis
source eis/bin/activate        # on Windows: eis\Scripts\activate
pip install -r requirements.txt
```

### 3. Download the EIS data

The tutorial uses Hinode/EIS Level-1 HDF5 observations from **4 April 2019, starting at 13:15:13 UT**.
Download both header and spectral data Level-1 HDF5 files from the
[NRL EIS data archive](https://eis.nrl.navy.mil/):

- `eis_20190404_131513.head.h5` (header and spectral window metadata)
- `eis_20190404_131513.data.h5` (spectral data)

Save them in the `data/` folder. These files are not included in this repository
because data files are large, and GitHub rejects files over 100 MB.
More information on the file format is in the
[EISPAC data guide](https://eispac.readthedocs.io/en/latest/guide/01-data.html).

### 4. Run the notebook

```bash
jupyter lab notebooks/Hinode_EIS_Python_tutorial.ipynb
```

Then run the cells from top to bottom (**Run → Run All Cells**).

## References

- Hinode mission: [Kosugi et al. 2007, Sol. Phys., 243, 3](https://ui.adsabs.harvard.edu/abs/2007SoPh..243....3K/abstract)
- EIS instrument: [Culhane et al. 2007, Sol. Phys., 243, 19](https://ui.adsabs.harvard.edu/abs/2007SoPh..243...19C/abstract)
- EISPAC documentation: <https://eispac.readthedocs.io/>
- EIS mapper (fields of view of EIS observations): <https://eismapper.pyoung.org/>

## Image credits

- Figure 1 (Hinode satellite illustration) is from
  [Narukage et al. 2011, Sol. Phys., 269, 169](https://link.springer.com/article/10.1007/s11207-010-9685-2).
- Figure 2 (EIS active region spectra) is from Dr. Sargam Mulay's
  [PhD thesis](https://www.repository.cam.ac.uk/items/aece9a26-e57a-4113-831b-c53cd167ed90).
- Figure 3 is from the [EIS mapper](https://eismapper.pyoung.org/html/2019/mapper_094.html).

Third-party images remain the property of their original authors and are not covered by this repository's license.

## License

The code in this repository is released under the [MIT License](LICENSE).

## Acknowledgements

Hinode is a Japanese mission developed and launched by ISAS/JAXA, with NAOJ as a
domestic partner and NASA and UKSA as international partners.
EIS data analysis uses [EISPAC](https://eispac.readthedocs.io/en/latest/index.html), developed at the
U.S. Naval Research Laboratory.

## Contact and Author

If you notice any errors or issues in this tutorial, or have suggestions for improvement, please feel free to contact me.

**Dr. Sargam Madhav Mulay**

- **Email:** [sargam.mulay@glasgow.ac.uk](mailto:sargam.mulay@glasgow.ac.uk), [sargamastro@gmail.com](mailto:sargamastro@gmail.com)
- **ORCID:** [0000-0002-9242-2643](https://orcid.org/0000-0002-9242-2643)
- **GitHub:** [Sargam Mulay](https://github.com/SargamMulay)
- **SciX:** [Publications by Sargam M. Mulay](https://scixplorer.org/search?p_=0&q=Mulay%2C+Sargam+M.&sort=date+desc%2C+bibcode+desc&fromADS=True&ads_compat=1&d=astrophysics)

---

**Last updated:** 20 December 2026
