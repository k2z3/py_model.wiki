## View
class TM1py.View(`cube: str`, `name: str`)

**Abstraction of TM1 View**
serves as a parentclass for TM1py.Objects.MDXView and TM1py.Objects.NativeView  
## View.body
body() → str

## View.cube
cube

## View.mdx
mdx

## View.name
name


## ViewAxisSelection
class TM1py.ViewAxisSelection(`dimension_name: str, subset: Union[TM1py.Objects.Subset.Subset, TM1py.Objects.Subset.AnonymousSubset]`)

**Describes what is selected in a dimension on an axis. Can be a Registered Subset or an Anonymous Subset**
## ViewAxisSelection.body
body

## ViewAxisSelection.body_as_dict
body_as_dict

## ViewAxisSelection.dimension_name
dimension_name

## ViewAxisSelection.hierarchy_name
hierarchy_name

## ViewAxisSelection.subset
subset


## ViewTitleSelection
class TM1py.ViewTitleSelection(`dimension_name: str, subset: Union[TM1py.Objects.Subset.AnonymousSubset, TM1py.Objects.Subset.Subset], selected: str`)

**Describes what is selected in a dimension on the view title.**
Can be a Registered Subset or an Anonymous Subset  
## ViewTitleSelection.body
body

## ViewTitleSelection.dimension_name
dimension_name

## ViewTitleSelection.hierarchy_name
hierarchy_name

## ViewTitleSelection.selected
selected

## ViewTitleSelection.subset
subset

