# Tweaked events
## PlaySoundAtEntityEvent edit
Edited to unfinalize volume and pitch, as well as making the call to playSound use the unfinalized values.
You can also utilize the sanity checking functionality by using the `validateItems` function, which will perform the sanity check on any ItemStack, Item or Block passed in whilst ignoring anything from other types. This is how the strings and chars present in regular recipe definitions do not automatically ruin the validation.