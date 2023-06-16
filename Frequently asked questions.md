## What are Stable Diffusion models and why do I need them?

Unpaint uses Stable Diffusion models to generate images based on user-provided textual descriptions, called _prompts_. These models have been exposed to a vast array of labeled images and trained on how to remove noise from them. During this process, the models learn the visual patterns associated with certain labels, and later they can synthesize them even if the input is pure noise.

For example the prompt `a lone pine tree on a hill` can be drawn by Stable Diffusion, as it has learned the visual concepts of `pine tree`, `hill` and `lone` by being exposed to a large number of photos, drawings and other images which showcase one or more of these.

As Stable Diffusion is open-source there are a large number of Stable Diffusion models which have been specialized in certain areas, such as generating high-quality landscapes, comic book style art or realistic character designs.

Unpaint itself does not contain any Stable Diffusion model - and as such it cannot draw images by itself, for that we must provide a valid Stable Diffusion model which Unpaint can load.

## If Stable Diffusion models draw the images, what does Unpaint do?

Even the most simple Stable Diffusion images are generated using an involved, multi-stage process:

- **Text tokenization**: the user-provided text is split-up into machine-readable integer numbers called _tokens_. Most tokens represent a human word, such as `space` and `water` are represented by the tokens 7857 and 2505 respectively.
- **Text encoding**: each token is converted to a vector of numbers, which can be thought of coordinates of the concept in an n-dimensional space. Sort of like representing a city's location on a map using latitude and longitude.
- **Denoising**: we generate an "image" of random noise, then iteratively try to remove the noise from the image. The process is guided by the text prompt describing what should be on it. A good analogy could be looking at clouds and trying to see patterns resembling animals in them.
- **Decoding VAE**: to increase efficiency, images are encoded into so-called _latent space__. Latent space allows processing images at a much lower resolution, where each value represents a block of pixels in the final image. VAE stands for Variadic Auto Encoder, a type of neural network which has been trained to compress and decompress images with minimal visual changes.

Each of these steps uses a different kind of model (neural network) with a different set of weights, where inputs and outputs are to be in a specific format for each step to work, while several mathematical transformations must be performed between steps. These image-generation pipelines are implemented by Unpaint.