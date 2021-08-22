# Welcome to the Reiswaage wiki!

This project shares an app that guides you through a data acquisition series of a Reiswaage measurement, giving live feedback to the current resultings, and suggests an effective measuring strategy for the selected conditions. The individual measurements can be skipped, corrected, and re-taken by manual selection.

### But what is a Reiswaage measurement? 
Usually, one takes a measurement value of an element with a measuring device, where the result is limited by the device's reading precision. E.g. a mass is measured with a scale with a certain precision. If you have a bunch of elements to be measured, let's say _n_, you cannot be more precise than the reading precision for an individual measurement. 
The Reiswaage approach considers numerous combinations of the _n_ elements, where for one combination the sum of the elements considered is determined. The final outcome is an estimate for the values for each of the elements. 

### What is the benefit of this approach? 
With this method, the error of your estimate underruns the reading precision of the device you are using! The more effort you invest, the more precise will be your estimate. Say, you have _n_ = 8 mass elements to be weighed. You could do 8 individual measurements and end up with the reading precision of the scale. Applying the Reiswaage approach with binary sequenciation, you can perform up to 2^8 = 256 measurements, as this is the number of different combinations of the 8 elements. 
That's exactly where the name Reiswaage (german for rice scale) comes from: You could turn every scale into a rice scale - and with the appropriate effort even with high precision! 

More details on the method together with analytical considerations supported by simulations that allow founded statistical statements will be published soon in a scientific paper.