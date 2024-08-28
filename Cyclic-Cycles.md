# E-TM-10-25 Possible Cyclic Cycles

The CDP4-COMET data model, derived from [ECSS-E-TM-10-25A-Annex-A](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/wiki/ECSS-E-TM-10-25A-Annex-A), is an object graph in which potential cyclic references can be created when the datatypes are instantiated. The creation of such cyclic data shall not be permiited by software implementations. The CDP4-COMET Webservices makes sure that cyclic data is avoided, the validations are implemented in the `SideEffects`. In case a cycle would be introduced in the dataset a `AcyclicValidationException` is thrown.

The following tables provide an overview of the datatypes where cylces may occur and a link to the CDP4-COMET Web Services source code where the potential for cyclic references are checked and prohibited. 

## EngineeringModel namespace

| Type                  | Possible Cycle Description  | Source code link |
| --------------------- | --------------------------- | ---------------- |
| BooleanExpression     | via term                    | [BooleanExpressionSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/9d3257a97f1a80a23aa41b5b0fdf6e4bf6e529b7/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/BooleanExpressionSideEffect.cs#L61) |
| ElementDefinition     | via containedElement.elementDefinition and referencedElement.elementUsage.elementDefinition and referencedElement.rootElement | [ElementDefinitionSideEffect](https://github.com/STARIONGROUP/CDP4-WebServices-Community-Edition/blob/9d3257a97f1a80a23aa41b5b0fdf6e4bf6e529b7/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/ElementDefinitionSideEffect.cs#L198) |
| ElementUsage          | via elementDefinition.containedElement | [ElementDefinitionSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/9d3257a97f1a80a23aa41b5b0fdf6e4bf6e529b7/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/ElementDefinitionSideEffect.cs#L198) |
| NestedElement         | via elementUsage.elementDefinition and via referencedElement.rootElement | persistence of NestedElements is an untested and unused feature of the CDP4 Webservices |
| ParameterGroup        | via containingGroup         | [ParameterGroupSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/9d3257a97f1a80a23aa41b5b0fdf6e4bf6e529b7/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/ParameterGroupSideEffect.cs#L178) |
| RequirementsGroup     | via group                   | [RequirementsGroupSideEffect](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/9d3257a97f1a80a23aa41b5b0fdf6e4bf6e529b7/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/RequirementsGroupSideEffect.cs#L87) |

The following classes can cause cycles that are not prohibited as they do not cause any unwanted side-effects.

| Type               | Possible Cycle Description |
| ------------------ | -------------------------- |
| BinaryRelationship | via term                   |
| MultiRelationship  | via term                   |

## SiteDirectory namespace

| Type                     | Possible Cycle Description  | Source code link |
| ------------------------ | --------------------------- | ---------------- |
| CompoundParameterType    | via component.parameterType | [CompoundParameterTypeBaseSideEffect](https://github.com/STARIONGROUP/CDP4-WebServices-Community-Edition/blob/9d3257a97f1a80a23aa41b5b0fdf6e4bf6e529b7/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/CompoundParameterTypeBaseSideEffect.cs#L107) |
| Category                 | via superCategory           | [CategorySideEffect](https://github.com/STARIONGROUP/CDP4-WebServices-Community-Edition/blob/9d3257a97f1a80a23aa41b5b0fdf6e4bf6e529b7/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/CategorySideEffect.cs#L59) |
| ConversionBasedUnit      | via referenceUnit           | [ConversionBasedUnitSideEffect](https://github.com/STARIONGROUP/CDP4-WebServices-Community-Edition/blob/9d3257a97f1a80a23aa41b5b0fdf6e4bf6e529b7/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/ConversionBasedUnitSideEffect.cs#L62) |
| DerivedQuantityKind      | via quantityKindFactor.quantityKind | [DerivedQuantityKindSideEffect](https://github.com/STARIONGROUP/CDP4-WebServices-Community-Edition/blob/development/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/DerivedQuantityKindSideEffect.cs#L84) |
| DerivedUnit              | via unitFactor.unit         | [DerivedUnitSideEffect](https://github.com/STARIONGROUP/CDP4-WebServices-Community-Edition/blob/9d3257a97f1a80a23aa41b5b0fdf6e4bf6e529b7/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/DerivedUnitSideEffect.cs#L90) |
| IterationSetup           | via sourceIterationSetup    | [IterationSetupSideEffect](https://github.com/STARIONGROUP/CDP4-WebServices-Community-Edition/blob/development/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/IterationSetupSideEffect.cs#L235) |
| MeasurementScale         | via mappingToReferenceScale.referenceScaleValue.container or mappingToReferenceScale.dependentScaleValue.container | [MeasurementScaleSideEffect](https://github.com/STARIONGROUP/CDP4-WebServices-Community-Edition/blob/development/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/MeasurementScaleSideEffect.cs#L89) |
| SiteReferenceDataLibrary | via requiredRdl             | [SiteReferenceDataLibrarySideEffect](https://github.com/STARIONGROUP/CDP4-WebServices-Community-Edition/blob/9d3257a97f1a80a23aa41b5b0fdf6e4bf6e529b7/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/SiteReferenceDataLibrarySideEffect.cs#L130) |
| SpecializedQuantityKind  | via general                 | [SpecializedQuantityKindSideEffect](https://github.com/STARIONGROUP/CDP4-WebServices-Community-Edition/blob/9d3257a97f1a80a23aa41b5b0fdf6e4bf6e529b7/CDP4WebServices.API/Services/Operations/SideEffects/Implementation/SpecializedQuantityKindSideEffect.cs#L59) |