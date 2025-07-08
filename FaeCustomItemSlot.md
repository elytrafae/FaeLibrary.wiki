FaeCustomUIItemSlot is a reimplementation of the vanilla item slot UI element, with the goals of allowing a lot more customization.

NOTE: FaeCustomUIItemSlot does NOT inherit from UIItemSlot! However, it acts like one!

It is heavily recommended to make subclasses for this class, I order to make use of the overridable method: `CanInsertItem`

Constructor:
FaeCustomUIItemSlot(Item[] inventory, int slot, float scale, int context)

NOTE: The context here is purely for display purposes. The slot's filter is entirely controlled by `CanInsertItem`