## `svyarpt`

✔️ commonly used by statistical agencies in the european union working group on statistics on income & living conditions (eurostat)

✔️ not tied to the inflation rate nor to a basket of goods or consumable products

✔️ generic calculation that can be broadly applied to different nations or regions

✔️ easy to understand: defaults to 60% of median income

❌ the 60% of median income used in ARPT might appear arbitrary for non-EU analyses

❌ does not account for the intensity/severity of poverty

❌

## `svyarpr`

✔️ EU standard like ARPT, easy to understand, interpret, and implement

✔️ proportion of individuals below ARPT -- a "companion" function that uses `svyarpt()` internally

✔️

❌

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

❌

❌

❌

## `svypoormed`

✔️ actual income below the threshold

✔️

✔️

❌

❌

❌


## `svygpg`

✔️

✔️

✔️

❌

❌

❌

## `svygini`

✔️

✔️

✔️

❌

❌

❌


## `svyfgt`

✔️ used widely because of ease of understanding / interpretation

✔️ allows an arbitrary poverty threshold

✔️ incorporates intensity and inequality among the poor

❌ no component that allows for time to exit poverty

❌

❌

## `svyfgtdec`

✔️

✔️

✔️

❌

❌

❌

## `svygei`

✔️

✔️

✔️

❌

❌

❌

## `svygeidec`

✔️

✔️

✔️

❌

❌

❌

## `svyjdiv`

✔️

✔️

✔️

❌

❌

❌

## `svyjdivdec`

✔️

✔️

✔️

❌

❌

❌

## `svylorenz`

✔️

✔️

✔️

❌

❌

❌

## `svyzenga`

✔️

✔️

✔️

❌

❌

❌

## `svywatts`

✔️ time to exit poverty interpretation: watts score divided by a growth rate

✔️ sensitive to inequality among the poor

✔️

❌ not defined for individuals with zero income

❌

❌

## `svywattsdec`

✔️

✔️

✔️

❌

❌

❌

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
