| Colname                   | dtype  | units     |  description |
|---------------------------|--------|-----------| --------------|
| id                        | >i8    | -         | unique id |
| coord_ra                  | >f8    | degrees   | ra  |
| coord_dec                 | >f8    | degrees   | dec  |
| parent                    | >i8    | -         | id of parent |
| mcal_flags                | >i4    | -         | flags for metacal processing |
| mcal_stamp_size           | >i4    | pixels    | size of each dimension of postage stamp |
| mcal_psf_flags            | >i4    | -         | flags for psf fitting |
| mcal_psf_g1_mean          | >f8    | -         | mean g1 of the psf, over all bands and epochs |
| mcal_psf_g2_mean          | >f8    | -         | mean g2 of the psf, over all bands and epochs |
| mcal_psf_T_mean           | >f8    | arcsec^2  | mean T=<x^2> + <y^2> of PSF, over all bands and epochs |
| mcal_psf_r_flags          | >i4    | -         | flags for r band psf fitting |
| mcal_psf_r_row            | >f8    | arcsec    | psf v offset from canonical center in r band |
| mcal_psf_r_col            | >f8    | arcsec    | psf u offset from cononical center in r band |
| mcal_psf_r_g1             | >f8    | -         | g1 for r band psf fit |
| mcal_psf_r_g2             | >f8    | -         | g2 for r band psf fit |
| mcal_psf_r_T              | >f8    | arcsec^2  | T=<x^2> + <y^2> for r band PSF fit |
| repeated for i and z bands| -      | -         | - |

