Thermal design is all about making sure that your power components are within their safe operating areas (SOAs). For semiconductor components such as transistors, this means keeping the junction temperature (Tj) below the it's rated maximum (Tjmax).
## Estimating Tj with thermal impedances
Temperature differences are often modelled in a manner very similar to voltage differences in an electrical circuit. In such a model, the flow of dissipated power (often referred to as Q) is analogous to electric current. The equivalent of an electrical resistance is a thermal resistance (with units of degrees per watt). The thermal "circuit" can be analyzed with equivalents to ohm's low, kcl, kvl, etc.

For a power semiconductor, the model will usually have two major thermal impedances. First is Rjc, which is the thermal resistance between the junction (where the dissipated power originates from) and the case. Rjc is typically given in the device datasheet. 

The other major thermal resistance is Rca, which is the thermal resistance between the case and ambient. Ambient is similar to "ground" in an electrical circuit. It's the potential against which everything else is compared, and its potential is completely independent of how much current/heat flows into or out of it.

Rjc and Rca sum to give Rja, the total junction-to-ambient thermal resistance. This is ultimately what we want to know.

Rjc is defined by the semiconductor's packaging, so you can be pretty confident in the Rjc found in the manufacturer's datasheet. Rca, however, is defined by everything outside the package, which is not under the manufacturer's control. Sometimes the datasheet will offer one or more values for Rca or Rja, but these are only valid for very specific configurations. Often these configurations are completely unrealistic. Google JESD and JEDEC for more info.


