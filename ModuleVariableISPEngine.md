This module implements variable ISP for electric engines capable of such, ie. VASIMR.

		MODULE
		{
			name = VariableISPEngine
			EnergyUsage = 1999.9
			UseDirectThrottle = false
			CurThrustSetting = 50

			VARIABLEISPMODE
			{
				name = #LOC_NFPropulsion_Multimode_Argon_Short
				IspThrustCurve
				{
					key = 3500 134.60
					key = 6000 73.50
					key = 8500 42.50
				}
			}
			VARIABLEISPMODE
			{
				name = #LOC_NFPropulsion_Multimode_Xenon_Short
				IspThrustCurve
				{
					key = 2000 279.00
					key = 4000 124.45
					key = 6000 66.80
				}
			}
		}

- `EnergyUsage`: how much ElectricCharge/second should be consumed by this engine.
- `UseDirectThrottle`: boolean; true/false, on wheather the engine should throttle it's ISP based on the engines throttle.(?)
- `CurThrustSetting`: -FigureOutLater-
- `VariableISPMode`: This automattically links itself to a primary or secondary engine mode. If the engine is multimode, there should be two instances of `VariableISPMode`, one for the primary engine mode and the other for the secondary. If the engine is not multimode, there should only be one instance of `VariableISPMode`
  - `name`: Ingame display name for the variable ISP mode. Can use Localization.
  - `ISPThrustCurve`
    - `key`: first value is ISP, second value is thrust in kilonewtons. There can be as many `key` as needed, but typically three will suffice. -ThisIsLinked/RelatedTo`CurThrustSetting`,FigueOutLater-


