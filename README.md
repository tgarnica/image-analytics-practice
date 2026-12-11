# image-analytics-practice
For GSBA 594 Take Home Assignment.

# GSBA 594 Image Analytics

This project compares two object detectors, SSDLite and Faster R-CNN,
on the same 10 images. The notebook reports prediction time, detected
objects, and confidence scores using a 50% confidence cutoff. It also
extracts each image's original width and height in pixels.

## How to run the notebook

1. Download `image_analytics_practice_FINAL_TG.ipynb` and open it in Jupyter.
2. Install the required packages if needed. In a notebook cell, run:
   `%pip install torch torchvision pillow pandas`
3. Put 10 images in the same folder as the notebook. Use JPG, JPEG,
   or PNG photos with recognizable objects such as people, animals,
   vehicles, or household items. Use the same set for both detectors.
4. Name one of the images `test.jpg` for the single-image test.
5. Run the notebook cells from top to bottom. The first run may
   download the pretrained model weights.
