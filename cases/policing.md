# Predictive policing · Where do tomorrow's reports come from?

[All cases](README.md) · [Week 3 · Fairness and explainability](../lectures/03.md)

In 2013 a Chicago police commander visited Robert McDaniel at home. His name had appeared on a list of people the police believed were at risk of involvement in a shooting, including as victims. What should the commander have been able to tell him about the reason for that visit? What could he contest?

Now change the unit of prediction from a person to a city block. **If a model sends officers to a block and they record more offenses there, did the forecast come true?**

## Two maps of Oakland

Kristian Lum and William Isaac studied how a place-based prediction system would direct policing using Oakland drug crime records. They also built a separate estimate of drug use from survey and population data. Put the maps in Figure 1 side by side. Police records concentrated activity in a few areas. Estimated drug use was much more dispersed.

Each map has limitations. A police record requires discovery and documentation. A survey relies on people reporting behavior, and projecting those responses onto neighborhoods adds uncertainty. Which map would you expect to change first if patrol patterns shifted overnight?

In the researchers' model, Black residents would experience targeted policing at roughly twice the rate of White residents. The authors then simulated what would happen if sending police to a location increased observed offenses there by 20%. They fed the extra observations into the next forecast. Targeted areas drew still more attention over time. The 20% was an assumption in a simulation, and the Oakland results describe modeled exposure. The Chicago visit was a separate, real event.

## Run two rounds on paper

Use this invented example. Suppose each neighborhood has 100 underlying incidents per week and an officer discovers one previously unrecorded incident per patrol hour. There are 20 hours to allocate next week.

| Neighborhood | Patrol hours this week | Recorded incidents |
| --- | ---: | ---: |
| North | 15 | 15 |
| South | 5 | 5 |

1. Allocate the next 20 hours in proportion to recorded incidents. Repeat for another week. What will the system learn about the neighborhood it visits less?
2. Keep the hours fixed but give officers in the more heavily patrolled area a 20% higher discovery rate. Recalculate expected reports and the following allocation. Which quantity actually changed?
3. Try using reports per patrol hour. What assumptions make that adjustment work here? Would it work if officers chose which streets to visit or if residents differed in their willingness to report a crime?
4. Propose one outcome that matters to residents and a way to measure it independently of the number of officers sent. Who could stop use of the system if the outcome worsened?

## Readings

- [Chicago Tribune reporting on the home visit (2013)](https://www.officer.com/home/news/11122970/chicago-police-using-heat-list-to-prevent-violence).
- [Lum and Isaac, *To predict and serve?* (2016)](https://doi.org/10.1111/j.1740-9713.2016.00960.x) · [Authors' overview](https://hrdag.org/2016/10/10/predictive-policing-reinforces-police-bias/). Read Figures 1 through 3 in sequence.

Continue with [testing for discrimination in traffic searches](audit.md). What can you infer when you only observe the outcome of a search if someone decided to conduct it?
