Version Alpha 0.0.12 build 20190805150523
- Input now times out every 2 seconds without user input, and cycles the keyboard hook off then on (This appears to be fast enough that keys are still captured consistently). This prevents issues with coming out of standby unloading the hook as well as other programs killing it. Will try other values until a good median is found.
- Backspace, use of the arrow keys, cut, copy, paste, will now clear the current buffer as well which prevents errors with macros not being seen and the misplacement of macro results due to cursor being moved.
