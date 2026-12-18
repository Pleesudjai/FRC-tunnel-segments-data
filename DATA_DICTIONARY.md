# Data dictionary

Data of the paper "Analytical Solutions for the Flexural Response of Fiber Reinforced Concrete Precast Tunnel Lining Segments" by C. Pleesudjai, D. Patel and B. Mobasher. The experimental program is reported by Patel et al. (2023), Cement and Concrete Composites 144, 105303, https://doi.org/10.1016/j.cemconcomp.2023.105303.

All files are UTF-8. CSV files open with lines starting `#` that state the content and the units of every column. Read them with `pandas.read_csv(path, comment="#")`. Units are SI throughout. Lengths are in mm, loads in N or kN as stated in the column name, stresses in MPa and strains are dimensionless unless the column name says microstrain (µε).

## Sign convention

| Quantity | Convention |
|---|---|
| Load | Total applied load, positive downward. Simulated loads are net of the self weight of the specimen. |
| Deflection | Midspan deflection, positive downward. |
| Tensile strain and stress | Positive in tension (tension law, bottom fiber strain `eps_bot`, crack width). |
| Compressive strain and stress | Positive magnitudes in the compression law (`omega`, `mu_c`). |
| DIC strain `exx`, `eyy`, `exy` | Green-Lagrange, positive in tension, `s` along the span and `t` over the depth of the specimen face. |
| Neutral axis depth | Measured from the top (compression) face unless stated. |

## Gauge lengths

| Measurement | Gauge |
|---|---|
| ASTM C1609 deflection | Net midspan deflection, span 450 mm, load points 150 mm apart. |
| ASTM C1609 DIC crack width | End-point opening between two DIC point clusters 150 mm apart, centred on the crack, 5 mm above the bottom face. |
| Full-scale deflection | Mean of four LVDTs at midspan (`LVDT1_mm` to `LVDT4_mm`). |
| Full-scale DIC crack width, end-point | Opening between two DIC point clusters 95 mm apart, centred on the crack, near the bottom face. |
| Full-scale string sensors | `SS1_mm` to `SS4_mm` as recorded. The mounted length is not stated in the processed records. |
| DIC strain field | Linear least-squares fit of the displacement over a circular window of radius 15 mm, grid step 24 pixel. |
| Simulated crack width, ASTM C1609 | `w_Lp_mm` = localized length used x bottom strain, and `w_150mm_gauge_mm` = 150 mm x bottom strain. |
| Simulated crack width, full-scale segments of the present program | `w_Lp_used_mm` = localized length used at the step x bottom strain (plotted in Fig. 6). |
| Simulated crack width, published segments (Fig. 18) | 200 mm sensor gauge x bottom strain, the mounted length of the crack sensors of the cited tests. |

## Replicates

Four ASTM C1609 prisms per mixture, labelled A to D, were tested from the batch of the full-scale segments. Ten full-scale flexural tests were scheduled. One PP14 test (N2) failed and is not included, so three valid flexural tests per mixture are released, ST50 N1, N2, N3, PP12 N1, N2, N4 and PP14 N1, N3, N4. Specimen PP12 N3 was used for a compression test and has no flexural record. String sensor readings are present in ST50 N3, PP12 N4 and PP14 N4, and the vendor DIC crack opening is present in the same three tests. The PP14 N3 record carries zero string sensor columns.

## Folder `beams_ASTM_C1609/`

| File | Content |
|---|---|
| `load_deflection/C1609_<MIX>_<A-D>.csv` | Load-deflection of each prism. `deflection_mm`, `load_N`. Each record is reduced to about 600 points with the peak load kept. |
| `load_deflection/C1609_<MIX>_average_band.csv` | Mean of the four prisms on a uniform deflection grid. `deflection_mm`, `load_mean_N`, `load_minus_1p64std_N`, `load_plus_1p64std_N`, `std_N`, `n_specimens` (number of prisms averaged at that deflection). |
| `load_deflection/C1609_<MIX>_average_fit_record.csv` | Average record that the material card of Table 1 was fitted to. `deflection_mm`, `load_N`, `load_minus_band_N`, `load_plus_band_N`, `std_N`. |
| `dic/C1609_dic_marked_states.csv` | The marked states 1 and 2 of the prism of each mixture imaged by DIC. `beam`, `point`, `stage` (image number), `load_kN`, `defl_mm`, `crack_s_mm`, `s_mid_mm`, `gauge_mm`, `w_end_mm`, `eps_smeared` = `w_end_mm`/`gauge_mm`, `n_left`, `n_right`, `outliers_dropped`. |
| `dic/C1609_dic_crack_opening_profiles.csv` | Crack opening over the depth at the marked states. `height_mm` above the bottom face, `w_mm`, `n_left`, `n_right`, `beam`, `point`, `stage`. |
| `dic/C1609_<MIX>_A_dic_crack_width_150mm.csv` | DIC crack width of prism A at every correlated image. `stage`, `time_load_s`, `load_kN`, `w_150mm_mm`, `n_left`, `n_right`. |
| `dic/strain_fields/C1609_<MIX>_A_point<1,2>_stage<s>.csv` | DIC field at a marked state. `s_mm`, `t_mm` (reference position, mm), `u`, `v`, `w` (displacement, mm), `x_px`, `y_px` (reference image pixel), `exx`, `eyy`, `exy` (Green-Lagrange strain), `mag` (in-plane displacement magnitude, mm). |

## Folder `full_scale_segments/`

Segments 1220 x 1270 x 190 mm, internal diameter 2670 mm, three-point bending over a 990 mm span with a line load across the 1220 mm width.

| File | Content |
|---|---|
| `test_records/FS_<MIX>_<N#>.csv` | Test record. `load_kN`, `deflection_mm` (mean of the four LVDTs), `LVDT1_mm` to `LVDT4_mm`, `SG1_strain` to `SG4_strain` (strain gauges, strain), `SS1_mm` to `SS4_mm` (string sensors), `DIC_crack_mm` (vendor DIC crack opening), `neutral_axis_1_4`, `neutral_axis_2_3` (neutral axis from gauge pairs, as recorded, normalized). Values were recorded in inch and lbf and are converted. |
| `dic_crack_width_95mm/FS_<MIX>_<N#>_dic_crack_width_95mm.csv` | DIC crack width at every correlated image. `stage`, `time_load_s`, `load_kN`, `w_95mm_mm` (3D end-point opening), `w_95mm_inplane_mm`, `n_left`, `n_right`, `string_sensor_mean_mm`. Blank values mark images where the clusters could not be tracked. |
| `dic/FS_dic_marked_states.csv` | Marked states 1′ (first peak), 1 (bottom of the first load drop) and 2. `panel`, `point`, `stage`, `load_kN`, `w_mm` (95 mm end-point opening), `w_beam_mm` (prism opening over 150 mm at the matched state), `Lp_smeared_mm` = 150 x `w_mm` / `w_beam_mm`. |
| `dic/FS_marked_states_on_load_deflection.csv` | The marked states placed on the load-deflection record (symbols of Fig. 5). `defl_mm`, `load_kN`, `P_at_row_kN`, `w_DIC_stage_mm`, `w_workbook_mm`. |
| `dic/FS_dic_crack_opening_profiles.csv` | Crack opening over the depth at the marked states. `height_mm`, `w_mm`, `n_left`, `n_right`, `panel`, `point`, `stage`. |
| `dic/strain_fields/FS_<MIX>_<N#>_point<1prime,1,2>_stage<s>.csv` | DIC field at a marked state, same columns as the prism fields. |

## Folder `inverse_analysis/`

| File | Content |
|---|---|
| `material_cards/<MIX>_material_card.json` | Material card of Table 1. `E_MPa`, `eps_cr`, `sigma_cr_MPa`, tension `beta`, `mu`, `eta` (all breakpoints, including the zero end and the end of the model domain), tension stress-strain points, compression `omega`, `mu_c`, `gamma`, `lambda_cu` and stress-strain points, the localization length of the prism (150 mm) and of the full-scale segment (`[Lp_cr, Lp_post]` and its law). |
| `simulated_ASTM_C1609/C1609_<MIX>_sim_load_deflection.csv` | Simulated prism response with the card of Table 1. `deflection_mm`, `load_N`. |
| `simulated_ASTM_C1609/C1609_<MIX>_sim_moment_curvature.csv` | Moment-curvature of the 150 x 150 mm section. `beta`, `moment_Nmm`, `curvature_per_mm`, `k_neutral_axis_ratio`. |
| `simulated_ASTM_C1609/C1609_<MIX>_sim_crack_width.csv` | `deflection_mm`, `load_N`, `eps_bot`, `Lp_used_mm`, `w_Lp_mm`, `w_150mm_gauge_mm`. |
| `simulated_full_scale/FS_<MIX>_sim_load_deflection.csv` | Simulated segment response. `deflection_mm`, `load_N`. |
| `simulated_full_scale/FS_<MIX>_sim_crack_width.csv` | `deflection_mm`, `load_kN`, `load_with_self_weight_kN`, `eps_bot`, `Lp_requested_mm`, `Lp_used_mm`, `w_Lp_used_mm`, `w_95mm_gauge_mm`. |

## File `validation_cases_parameters.csv`

One row per simulated case of the paper, the three mixtures of the present program (prism cards `C1609_<MIX>` and full-scale runs `Mob2019_<MIX>`) and the published segments of Tables 2 and 3. Columns: `E_MPa`, `eps_cr`, `sigma_cr_MPa`, `beta_2` to `beta_4`, `mu_2` to `mu_4`, `eta_1` to `eta_4`, `omega_1`, `lambda_cu`, `mu_c_1`, `gamma`, `eta_c_2`, the complete breakpoint vectors `beta_points`, `mu_points`, `omega_points`, `mu_c_points`, section `b_mm`, `h_mm`, `span_mm`, `loading`, `Lp_mm`, `Lp_law`, and per bar layer `alpha_d_over_h`, `depth_mm` (from the top face), `rho_As_over_bh`, `n_Es_over_E`, `kappa`, `mu_s`, `eps_su`, `law`, `chi_points` (bar strain / eps_cr) and `sigma_points` (bar stress / sigma_cr). `check_against_manuscript_table` compares each case with the values printed in Table 1 or Table 3 at the printed precision.

Case keys: `Car2011_*` Caratelli et al. (2011), `Car2012_*` Caratelli et al. (2012), `Con2017_*` Conforti et al. (2017), `Con2019_*` Conforti et al. (2019), `Tra2022_*` Trabucchi et al. (2022), `Hos_*` Hosseini et al. (2022), `Abbas_SFRC` Abbas et al. (2014), `Mob2019_*` and `C1609_*` the present program. `_NOR` marks a hybrid segment simulated without its bars. `Hos_7G5_BS` carries the bar law of the bond-slip analysis, `_PB` the coupon law with perfect bond.

## Folder `sections/`

One JSON per case. `section` (`b_mm`, `h_mm`), `segment` (internal diameter, thickness), `test` (span, loading in the model, load application, load across the width, supports), `localization_length_Lp_mm`, `reinforcement` (per layer, position, depth from the top face, `alpha_d_over_h`, `rho_As_over_bh`, bar count and diameter reported by the source and the bar count implied by the model reinforcement ratio), `drawing` (bar centres across the width, cover to the bar centre, stirrup diameter and spacing and closed links, where the paper draws them) and `source_reported` (concrete strength and its basis, fibers, reinforcement ratio reported and modelled).

## Folder `figure_data/`

One JSON per figure panel, `Figure_<N><panel>.json`. Each holds `figure`, `panel`, `title`, `x_axis`, `y_axis` and `series`, or `subplots` where a panel has several axes. Each series carries `name`, `role`, `x`, `y`, `x_unit`, `y_unit` and, where it applies,

- `role`, one of `experiment`, `experiment_symbols` (the display subset of a record drawn with symbols), `experiment_band`, `simulation`, `limit_state` (simulated event, with `event`), `test_event` (event reported by the test), `marked_state`, `reference_line`, `material_law`, `fit`.
- `case_key`, `parameters` and `section`, the row of `validation_cases_parameters.csv` and the section JSON used for the simulation.
- `source`, the full citation. Experimental curves of other programs are digitized from the published figures of the cited sources and are marked "digitized from published figure". The original data belong to the cited authors.
- `plot_offset_x`, the shift applied along the x axis where several cases share one panel (Figs. 9, 10, 18). The `x` values in the files are unshifted.
- `verified_against_source`, the result of comparing the plotted series with its source file.

Figures 1 and 13 are schematics and carry their drawing lines and labels only. Figure 5(a) is a photograph and drawing of the test setup. Figures 3, 4 and 6(b) were composed from Grapher and DIC images and their JSON was rebuilt from the data of those images.

## Notes on the data

- The Fig. 3 band is labelled 95% CI in the figure. It is the mean plus and minus 1.64 standard deviations of four prisms.
- The simulated prism curves of PP12 and PP14 drawn in Fig. 3 use earlier cards, recorded in `card_used` of `Figure_3.json`. The simulations with the cards of Table 1 are in `inverse_analysis/simulated_ASTM_C1609/`.
- The average of the PP14 prisms in `beams_ASTM_C1609/load_deflection/C1609_PP14_average_band.csv` departs from the mean drawn in Fig. 3 by up to 12.9 kN beyond 0.5 mm deflection. The two averages were computed from different processing of the prism records. The individual prism records are released for an independent average.
- The vendor DIC crack opening `DIC_crack_mm` agrees with the 95 mm end-point measure at the peak load of PP14 N4 (2.39 mm against 2.27 mm). Values beyond the 5 mm range of Fig. 6 were not used in the paper and were not checked.
- The string sensor columns of PP12 N4 hold spikes of up to 2130 mm that are loss of reading, not crack opening.
- The full-scale DIC fields and images of every image stage are not included, only the marked states (about 2,500 fields in total).
