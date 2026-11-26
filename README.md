# Kernel Messages Popup Window.

Background process/script waits for new kernel messages and pops up a terminal running "dmesg -wT" to display them.
It's a normal terminal that the user can hide or move around.
The underlying wait might have to use dmesg to get the same filtering.
Using dmesg gets me the syntax coloration and tail/following behavior--there
may be related messages following the first one.
