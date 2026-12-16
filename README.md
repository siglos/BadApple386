# BadApple386
Play Bad Apple !! movie on a 386SX computer from a floppy


This project allow you to play the movie on a 386SX computer with 2M memory, and there are also floppy images for 4M and 8M memory to get better watching experience.
We play the movie using 80x25 text mode. Instead of default font, we train the glyphs to best match the pictures, and using all kinds of technique and trick to make a perfect replica in two color mode. We've tried all kinds of methods to improve the quality, pixel by pixel, and now the best one reaches 99.7483%, yielding 4.2M wrong of 1.6B pixels in total.

The audio is also available using PC speaker. And the floppy image is shipped with the boot section to use un-real mode in 386+ environment to get access to 1M Ram and above. To save the bytes, compression and optimization cost most of the time, we can confidently say what we have shipped is very close to the theoretical optimum. Currently we do not want to introduce the lzma compression, while we reply on improved lzss and Huffman, now our method beats lzma e9 monolithic by 0.5% but still lose multi-stream by ~3.6%.

Details can be found at frontier.html. Source code would be available after we've closed the journey but now the optimization work is on going.
