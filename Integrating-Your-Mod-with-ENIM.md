# Note: This page, like ENIM itself, is a work in progress and may be updated some time after features are added to ENIM.
ENIM provides a framework for adding customizable entity models. However, by default no entities have custom models. Vanilla entities come bundled with ENIM itself, but mod-added entities need to be added separately. This page describes the ENIM entity render framework and the steps necessary to add custom models to the entities in your mod.

## The RenderState Format
Under ENIM, entity renders contain a map relating the state of an entity to a model, similar to the BlockState system for blocks in vanilla. `RenderState`s are exactly like `IBlockState`s, except that they implement a different interface and do not contain the `#getBlock()` method. To obtain a `RenderState`, call `getStateManager().getDefaultState()` in the render class and set the state properties appropriately.

## ReloadableRender
The underpinnings of ENIM renders rest on this interface: `ReloadableRender`. The interface allows for ENIM to reload renders and their models when the resources are reloaded. While you can implement this interface directly, ENIM provides a set of base classes to extend that implement the reloading functions of the interface. These classes are covered later.
* [ENIMRender\<T\>](#enimrendert): The base class for entity renders.
* [LivingRender\<T\>](#livingrendert): The base class for living entity renders.
* [ENIMTileEntityRender\<T\>](#enimtileentityrendert): The base class for tile entity renders.

### ENIMRender\<T\>
The abstract class `ENIMRender<T>` is the base class for all reloadable entity renders. All the functionality related to reloading the render and basic functionality to rendering is provided. To create a basic entity render, one need only to extend this class and implement the method `getStateFromEntity(T)`, which returns a `RenderState` based on the properties of the passed entity. 

### LivingRender\<T\>
The abstract class `LivingRender<T>` is a subclass of `ENIMRender<T>` for use with living entities (those which extend `EntityLivingBase`). The `LivingRender<T>` class contains additional functionality related to the rendering of living entities, such as [cont.]

### ENIMTileEntityRender\<T\>
The abstract class `ENIMTileEntityRender<T>` is the base class for all reloadable tile entity renders. This class is similar to the [ENIMRender\<T\>](#enimrendert) class, but is for tile entities. To create a basic tile entity render, one need only extend this class and implement the method `getStateFromTile(T)`, which returns a `RenderState` based on the properties of the passed tile entity.