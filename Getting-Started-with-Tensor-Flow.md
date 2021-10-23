### FTC Tensor Flow Machine Learning Tools
https://ftc-ml.firstinspires.org/ 

### User Guide
https://github.com/FIRST-Tech-Challenge/fmltc/blob/main/doc/usage.md

### Team Element Design Guidance
 - TensorFlow (TF) is generally bad at detecting objects that are small. Ideal training data includes close-up images but also farther-away images (to allow the model to understand different sizes of objects); TF has a “data augmentation” feature where it can automatically take an image and then shrink it progressively smaller and smaller and fill the empty background space with a black background, and it can also auto-flip the images to give even more training data.
 
- You also want to have as many objects as you can in the same image - if you have objects (like bananas) next to rubber duckies, you can train TensorFlow to ignore the bananas (and not accidentally classify a banana as a rubber duckie) by not labeling them but still having them in the same image with the duckies - unlabeled objects are still “classified” as “background” objects. Objects that you want to have "learned" (but not confused with other objects) such as a block and a duck don't necessarily have to be in the same image in order for the model to be trained such that they can be detected together in the same image later.

- Data sets with consistent backgrounds are important (e.g. Take video on the playing field for training).  The perfect data sets have consistent backgrounds (floor tiles, field walls, game pieces, bumps, etc…) that match up with what they’ll see in the game. 
 
- TensorFlow is not really great at recognizing geometries, but it’s really good at identifying visual/color textures. Like zebra stripes. Or really bright colors that aren’t anywhere else. The bigger the objects (in the image) the better. Also make sure you’re using rigid objects (as opposed to “floppy” objects).

- Craig: I think if you printed something in multiple colors, paint the engraved number, and do so on each side, you'd satisfy the visual/color textures thing. I think what you want is to have all the game elements in the image and only classify the team element.  That teaches TF that those other things are not team elements. And if you do this on the field I think you'll get pretty good results.

