# Note: This page, like ENIM itself, is a work in progress and may be updated some time after features are added to ENIM.
ENIM provides a framework for adding customizable entity models. However, by default no entities have custom models. Vanilla entities come bundled with ENIM itself, but mod-added entities need to be added separately. This page describes the ENIM entity render framework and the steps necessary to add custom models to the entities in your mod.

## The RenderState Format
Under ENIM, entity renders contain a map relating the state of an entity to a model, similar to the BlockState system for blocks in vanilla.

## ReloadableRender
The underpinnings of ENIM renders rest on this interface: `ReloadableRender`. The interface allows for ENIM to reload renders and their models when the resources are reloaded. While you can implement this interface directly, ENIM provides a set of base classes to extend that implement the reloading functions of the interface. These classes are covered later.
* [ENIMRender\<T\>](#enimrendert): The base class for entity renders.
* [LivingRender\<T\>](#livingrendert): The base class for living entity renders.
* [ENIMTileEntityRender\<T\>](#enimtileentityrendert): The base class for tile entity renders.

### ENIMRender\<T\>
The abstract class `ENIMRender<T>` is the base class for all reloadable entity renders. All the functionality related to reloading the render and basic functionality to rendering is provided. To create a basic entity render, one need only to extend this class and implement the method `getStateFromEntity(T)`, which returns a [RenderState](#renderstates) based on the properties of the passed entity. 