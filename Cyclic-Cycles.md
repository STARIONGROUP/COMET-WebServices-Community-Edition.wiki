# E-TM-10-25 Cyclic References

The CDP4-COMET data model, derived from [ECSS-E-TM-10-25A-Annex-A](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/wiki/ECSS-E-TM-10-25A-Annex-A), is an object graph in which potential cyclic references can be created when the datatypes are instantiated. The creation of such cyclic data shall not be permitted by software implementations. The CDP4-COMET Webservices makes sure that cyclic data is avoided, the validations are implemented in the `SideEffects` classes under [`CometServer/Services/Operations/SideEffects/Implementation`](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/tree/master/CometServer/Services/Operations/SideEffects/Implementation). When a cycle would be introduced an `AcyclicValidationException` is thrown.

The following tables provide an overview of the datatypes where cycles may occur and a link to the CDP4-COMET Web Services source code where the potential for cyclic references is checked and prohibited.

## EngineeringModel namespace

| Type                  | Possible Cycle Description  | Source code link |
| --------------------- | --------------------------- | ---------------- |
| BooleanExpression     | via term                    | [BooleanExpressionSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/BooleanExpressionSideEffect.cs) |
| ElementDefinition     | via containedElement.elementDefinition and referencedElement.elementUsage.elementDefinition and referencedElement.rootElement | [ElementDefinitionSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/ElementDefinitionSideEffect.cs) |
| ElementUsage          | via elementDefinition.containedElement | [ElementDefinitionSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/ElementDefinitionSideEffect.cs) |
| Folder                | via containingFolder        | [FolderSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/FolderSideEffect.cs) |
| NestedElement         | via elementUsage.elementDefinition and via referencedElement.rootElement | persistence of NestedElements is an untested and unused feature of the CDP4 Webservices |
| ParameterGroup        | via containingGroup         | [ParameterGroupSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/ParameterGroupSideEffect.cs) |
| RequirementsGroup     | via group                   | [RequirementsGroupSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/RequirementsGroupSideEffect.cs) |

The following classes can cause cycles that are not prohibited as they do not cause any unwanted side-effects.

| Type               | Possible Cycle Description |
| ------------------ | -------------------------- |
| BinaryRelationship | via term                   |
| MultiRelationship  | via term                   |

## SiteDirectory namespace

| Type                     | Possible Cycle Description  | Source code link |
| ------------------------ | --------------------------- | ---------------- |
| Category                 | via superCategory           | [CategorySideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/CategorySideEffect.cs) |
| CompoundParameterType    | via component.parameterType | [CompoundParameterTypeBaseSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/CompoundParameterTypeBaseSideEffect.cs) |
| ConversionBasedUnit      | via referenceUnit           | [ConversionBasedUnitSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/ConversionBasedUnitSideEffect.cs) |
| DerivedQuantityKind      | via quantityKindFactor.quantityKind | [DerivedQuantityKindSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/DerivedQuantityKindSideEffect.cs) |
| DerivedUnit              | via unitFactor.unit         | [DerivedUnitSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/DerivedUnitSideEffect.cs) |
| IterationSetup           | via sourceIterationSetup    | [IterationSetupSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/IterationSetupSideEffect.cs) |
| MeasurementScale         | via mappingToReferenceScale.referenceScaleValue.container or mappingToReferenceScale.dependentScaleValue.container | [MeasurementScaleSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/MeasurementScaleSideEffect.cs) |
| ParameterTypeComponent   | via parameterType (when the referenced parameterType is a CompoundParameterType containing the component itself) | [ParameterTypeComponentSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/ParameterTypeComponentSideEffect.cs) |
| SiteReferenceDataLibrary | via requiredRdl             | [SiteReferenceDataLibrarySideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/SiteReferenceDataLibrarySideEffect.cs) |
| SpecializedQuantityKind  | via general                 | [SpecializedQuantityKindSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/SpecializedQuantityKindSideEffect.cs) |
| UnitFactor               | via unit (when the referenced unit is a DerivedUnit containing the factor itself) | [UnitFactorSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/master/CometServer/Services/Operations/SideEffects/Implementation/UnitFactorSideEffect.cs) |
