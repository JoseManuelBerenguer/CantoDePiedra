# CantoDePiedra
Application that uses terrestrial elevation data to build the behaviour of a sound installation

This work is not a sonification. It uses sounds derived from various sonification processes. For this reason, what is heard should not be expected to constitute a sonic transduction of the island of La Palma in the Canary Islands. Rather, it is the creation of a sound environment based on the island’s topography, and for that reason it was considered a soundscape work and included in the *Islas Resonantes* call coordinated by José Iges and Concha Jerez.

When I first saw the spectrum of a sound, I was struck by its resemblance to a mountain. They are not the same, of course. The distribution of energy across the frequency bandwidth over the duration of a sound tends to form structures that are close to parallel. The valleys and ridges in a sound spectrum are parallel, whereas the valleys and ridges of mountains tend instead to diverge or converge in the opposite direction. I therefore thought it would be interesting to make a mountain sound by reconstructing its shape in the time domain, treating that shape as if it were a spectrum.

From a computational point of view, this is not difficult nowadays. One only needs the volumetric data of the mountain and to apply an inverse Fourier transform to them. This produces a signal that can have a sonic correlate, provided the appropriate tools are available. Carrying out the operation itself is not difficult. What was truly arduous, at the time I conceived the piece, was finding volumetric data for mountains without having to spend money.

For some time I searched for a way to obtain such data, until I learned about NASA’s SRTM project (Shuttle Radar Topography Mission), whose aim was to obtain a digital elevation model by means of two radar devices installed on a space shuttle which, over the course of 11 days, flew over the entire surface of the Earth. The resulting data are freely accessible from the [SRTM](http://www2.jpl.nasa.gov/srtm/) project website.

The data format, essentially 16-bit values organised as two bytes in little-endian order, is capable of encoding elevations between -32,768 m and 32,767 m. The data are sampled at intervals of 3 arc-seconds and contain 1,201 lines with 1,201 samples each. This represents a square matrix containing one elevation value for each point, corresponding in reality to a square of approximately 90 metres. This is the resolution of the data type I chose for the representation. It was possible to use other files with a higher resolution of 30 metres per point, but my computer was already struggling sufficiently to represent the elevations of a square geographical area 108.09 km on each side at the lower resolution. At higher resolution, everything would have been considerably more difficult.

My software, which I wrote in MaxMSP-Jitter, stores these elevations in matrices that are used to deform the surface of a NURBS (*Non-Uniform Rational B-Spline*), a key element in most 3D working environments. In the application’s initial image, the representation of the island of La Palma can be seen directly from above. Some of its major geographical structures are clearly visible, such as the Caldera de Taburiente and the island’s volcanic formations.

An island is a formation that appears as an isolated entity on a map. From the perspective of 3D work, it is very easy to imagine travelling across its surface by flying from one end to the other, following different directions indicated by the compass rose. This is precisely what my application does. It takes the island’s data as though it were flying over the island along various directions and over arbitrarily chosen distances.

Since I decided to adopt the wind as part of the conceptual imagery of the composition, I thought that noise should play an important role in it. In fact, a mountain or an island treated as a spectrum is quite noisy. The resulting sounds are forms of Brownian noise. But I wanted to pay an even greater tribute to the wind, so I decided to filter white noise using the terrestrial elevation data corresponding to the island.

There are, of course, many ways of doing this. One approach consists of multiplying the spectrum obtained from the elevation data, as the island is traversed in a particular direction, by the spectrum of white noise. In the time domain, this is equivalent to the convolution of the signals corresponding to those spectra: namely, the Brownian noise corresponding to the island and the white noise poetically associated with the wind. The patch performs all the functions described above.

All the images of the island of La Palma produced by the application are derived from file 2818, corresponding to 28 degrees latitude and 18 degrees longitude. The patch takes the data obtained from the initial reading and interpretation of the terrestrial elevation file and stores them in a special matrix containing each of the 1,442,401 deformation points of the NURBS.

At this stage, the images of the island shown above are generated. On the right-hand side of the central area of the patch, in addition to the object that generates the NURBS, one can see the controls for the camera, the camera target, and the position and rotation of the island.

Once normalised to values between 0 and 1, the NURBS image is sent outside the patch so that another structure can analyse this information and transform it into sound. To perform this operation, the patch takes each line of the matrix and reverses it. The original and reversed versions are then concatenated to form a matrix that can be interpreted as a spectrum by an inverse Fast Fourier Transform algorithm.

# Getting started

Download and uncompress the zip file and runt the 0.cantodepiedra.maxpat document in a Max environment. 

Please, consider that this is an old application that could not run properly in new operating systems. It has been tested on Max 9.1.4 on a M2 MacBook Pro under Sequoia 15.5 (24F74)
