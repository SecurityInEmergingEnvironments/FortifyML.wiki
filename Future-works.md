Future features may include:
### Estimate inference time of denoisers on different hardware:
   * Can use third-party data of GPU performance comparison to estimate inference time of denoisers.
   * Estimation may involve using a Linear regression model.
   * Use case: Users may want to generate recommendations based on different GPU.
### User-defined visualization component
   * Pareto fronts: Users can specify the units for the X and Y-axis.
   * Each recommendation can be presented as a single block or loading user-defined recommendation visualization components.
### Smart & Dynamically created suggestion list:
   * Dynamically add fill suggestions based on constraint/defender/attacker classes.
   * User can manually modify suggestion lists.
   * Loading Input JSON file can populate suggestion lists.
### Weigh the result of different parameters:
   * Specify that the results are weighted across datasets and/or attacks.
   * For example, PGD and other similar attacks are too expensive for the attacker, so launching FGSM makes the most sense; therefore, weighting 90% FGSM and 10% of the rest of the attack algorithms.