## SSDMobileNetV2
* rearch/object_detection/samples/configs/ssdlite_mobilenet_v2_coco.config
* research/object_detection/builders/box_predictor_builder.py
  ```python
  def build_convolutional_box_predictor
  ```
* research/object_detection/predictors/convolutional_box_predictor.py
  ```python
  class ConvolutionalBoxPredictor(box_predictor.BoxPredictor)
  ```
* research/object_detection/meta_architectures/ssd_meta_arch.py
  ```python
  class SSDFeatureExtractor(object)
  ```
* research/object_detection/models/ssd_mobilenet_v2_feature_extractor.py
  ```python
  class SSDMobileNetV2FeatureExtractor(ssd_meta_arch.SSDFeatureExtractor)
  ```