## `svyarpt`

✔️ commonly used by statistical agencies in the european union working group on statistics on income & living conditions (eurostat)

✔️ not tied to the inflation rate nor to a basket of goods or consumable products

✔️ generic calculation that can be broadly applied to different nations or regions

✔️ easy to understand: defaults to 60% of median income

❌ the 60% of median income used in ARPT might appear arbitrary for non-EU analyses

❌ does not account for the intensity/severity of poverty

❌ not really a poverty measure, but an estimated poverty threshold/povertyline

## `svyarpr`

✔️ EU standard like ARPT, easy to understand, interpret, and implement

✔️ proportion of individuals below ARPT -- a "companion" function that uses `svyarpt()` internally

✔️ measure is easy to understand 

❌ does not account for the intensity or inequality among the poor

❌ 

❌

## `svyrmir`

✔️ mainly useful for studies of the income of the elderly following EU definitions

✔️

✔️

❌ solely a measure of medians and does not fully account for the income distribution

❌

❌

## `svyrmpg`

✔️ how poor are those below the ARPT?

✔️ relative median poverty gap (RMPG) expressed as a percentage of the threshold

✔️

❌ not very common outside the EU

❌

❌

## `svypoormed`

✔️ median income among those below the threshold

✔️

✔️

❌ not very common outside the EU

❌ 

❌


## `svygpg`

✔️ easy to understand

✔️

✔️

❌ not an inequality measure in the Pigou-Dalton Principle sense

❌ ignores inequality among men and women

❌ binary gender only

## `svygini`

✔️ direct relationship with the Lorenz curve

✔️ most used inequality measure

✔️ [0,1]-bounded, easy to compare 

✔️ allows for zero incomes 

❌ no easy direct interpretation

❌

❌


## `svyfgt` & `svyfgtdec`

✔️ used widely because encompasses interpretable measures

✔️ allows an arbitrary poverty threshold

✔️ can incorporate intensity and inequality among the poor

✔️ when `g >= 2`, measure can be decomposed in interpretable measures of extension, intensity and inequality in poverty

❌ no component that allows for time to exit poverty

❌ becomes increasingly difficult to interpret as `g` parameter grows

❌


## `svygei` & `svygeidec`

✔️

✔️

✔️

❌

❌

❌

## `svyjdiv` & `svyjdivdec`

✔️

✔️

✔️

❌

❌

❌


## `svylorenz`

✔️ graphical device for understanding inequality measurement

✔️ simple to understand

✔️ conveys information about inequality across the entire income distribution

✔️ Lorenz dominance and inequality measure ordering

❌ testing Lorenz dominance is difficult

❌

❌

## `svyzenga`

✔️ [0,1]-bounded

✔️ can account for zero incomes

✔️ not extremely sensitive to top incomes

✔️ can be indirectly interpreted using a transformation of the Lorenz curve

❌ very uncommon

❌ difficult to find applications to compare

❌ difficult to explain

## `svywatts` & `svywattsdec`

✔️ time to exit poverty interpretation: watts score divided by a growth rate

✔️ sensitive to intensity and inequality among the poor

✔️ can be decomposed into interpretable measures

❌ not defined for individuals with zero income

❌ interpretation is not very straightforward

❌ less common than the FGT measures nowadays


## `svyatk`

✔️

✔️

✔️

❌

❌

❌


## `svyrich`

✔️

✔️

✔️

❌

❌

❌
