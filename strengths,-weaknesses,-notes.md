## `svyarpt`

✔️ commonly used by statistical agencies in the european union working group on statistics on income & living conditions (eurostat)

✔️ not tied to the inflation rate nor to a basket of goods or consumable products

✔️ generic calculation that can be broadly applied to different nations or regions

✔️ easy to understand: defaults to 60% of median income

❌ the 60% of median income used in ARPT might appear arbitrary for non-EU analyses

❌ does not account for the intensity/severity of poverty

❌ not really a poverty measure, but an estimated poverty threshold/poverty line

## `svyarpr`

✔️ EU standard like ARPT, easy to understand, interpret, and implement

✔️ proportion of individuals below ARPT -- a "companion" function that uses `svyarpt()` internally

✔️ measure is easy to understand 

❌ does not account for the intensity or inequality among the poor

❌ not very common outside of the EU

❌ just another name for the `svyfgt( g = 0 , thresh = "relq" )`

## `svyrmir`

✔️ mainly useful for studies of the income of the elderly following EU definitions

✔️ a ratio of medians

✔️ less sensitive to outliers

❌ solely a measure of medians and does not fully account for the income distribution

❌ not very common outside of the EU

❌ hard to interpret

❌ not (necessarily) a dependency measure

❌ not an inequality measure (fails the Pigou-Dalton principle)

❌ not (exactly) a poverty measure (fails the poverty-focus axiom)

## `svyrmpg`

✔️ how poor are those below the ARPT?

✔️ median poverty gap expressed as a percentage of the threshold

✔️ useful for understanding the depth of poverty

❌ not common outside of the EU

❌ not immediately interpretable in terms of income

❌

## `svypoormed`

✔️ median income among those below the threshold

✔️ useful for understanding the depth of poverty

✔️ related to the RMPG

❌ not very common outside the EU

❌ not immediately interpretable in terms of the poverty gap

❌

## `svygpg`

✔️ easy to understand

✔️ the difference of men and women average wages expressed as a fraction of average men wages

✔️ alternatively: the average women wage is $(1 - GPG) \times$ average men wage

❌ not an inequality measure in the Pigou-Dalton Principle sense

❌ ignores within-inequality among men and among women

❌ binary gender only

## `svygini`

✔️ direct relationship with the Lorenz curve

✔️ most used inequality measure

✔️ [0,1]-bounded, easy to compare 

✔️ allows for zero incomes 

❌ hard to interpret without a graphical device

❌ more sensitive to outliers (when compared to `svyzenga`)

❌ 
https://pubmed.ncbi.nlm.nih.gov/26292521/

https://www.jstor.org/stable/2142862

## `svyfgt` & `svyfgtdec`

✔️ used widely because encompasses interpretable measures

✔️ allows an arbitrary poverty threshold

✔️ can incorporate intensity and inequality among the poor

✔️ when `g >= 2`, measure can be decomposed in interpretable measures of extension, intensity and inequality in poverty

❌ scales are dependent on `g`

❌ becomes increasingly difficult to interpret as `g` parameter grows

❌ no component that allows for time to exit poverty, unlike the watts index

## `svygei` & `svygeidec`

✔️ flexible inequality-aversion parameter -- varying its epsilon parameter can highlight the effect of inequality in different parts of the income distribution

✔️ can be group-decomposed into within-inequality and between-inequality

✔️ this parameter can also be (somewhat) tuned to be less affected by outliers

❌ does not handle zero or negative incomes

❌ hard to interpret

❌ can be very sensitive to outliers

## `svyjdiv` & `svyjdivdec`

✔️ can be interpreted in terms of GEI indices

✔️ can be group-decomposed into within-inequality and between-inequality

✔️ does not need to (explicitly) choose inequality aversion parameters

❌ does not handle zero or negative incomes

❌ hard to interpret

❌ the decomposition interpretation is not exactly the same as the GEI, but very similar

## `svylorenz`

✔️ graphical device for understanding inequality measurement

✔️ simple to understand

✔️ conveys information about inequality across the entire income distribution

✔️ Lorenz dominance and inequality measure ordering

❌ testing Lorenz dominance is difficult

❌ can hide inequality in the top or bottom

❌ cannot be summarised into a single number

## `svyzenga`

✔️ [0,1]-bounded

✔️ can account for zero incomes

✔️ not extremely sensitive to top incomes

✔️ can be interpreted using (a transformation of) the Lorenz curve

❌ very uncommon

❌ difficult to find applications to compare

❌ difficult to explain

## `svywatts` & `svywattsdec`

✔️ time to exit poverty interpretation: watts score divided by a growth rate

✔️ sensitive to intensity and inequality among the poor

✔️ can be decomposed into interpretable measures

❌ not defined for individuals with zero or negative incomes

❌ interpretation is not very straightforward

❌ less common than the FGT measures nowadays

## `svyatk`

✔️ is defined in terms of an interpretable utility function

✔️ has a direct (but non-linear) relationship to `svygei`

✔️ has an interpretable inequality aversion parameter

❌ does not handle zeroes or negative incomes

❌ the decomposition interpretation is not exactly the same as the GEI, but very similar (not implemented, though)

❌ not very common

## `svyrich`

✔️ focuses on the top -- i.e., the "rich"

✔️ can have an inequality or polarization interpretation

✔️ interesting complementary approach to income inequality or polarization 

❌ hard to interpret as parameters change

❌ convex richness measures are severely affected by outliers, unreliable for inference

❌ requires a richness line defition

❌ hardly ever used
