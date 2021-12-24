## SSD vs SSDLite
```sh
diff -u ./configs/ssd_mobilenet_v1_coco.config ./configs/ssdlite_mobilenet_v1_coco.config 
```
```diff
--- ./configs/ssd_mobilenet_v1_coco.config	2020-06-19 20:52:09.137445301 +0900
+++ ./configs/ssdlite_mobilenet_v1_coco.config	2020-06-19 20:52:09.137445301 +0900
@@ -1,4 +1,4 @@
-# SSD with Mobilenet v1 configuration for MSCOCO Dataset.
+# SSDLite with Mobilenet v1 configuration for MSCOCO Dataset.
 # Users should configure the fine_tune_checkpoint field in the train config as
 # well as the label_map_path and input_path fields in the train_input_reader and
 # eval_input_reader. Search for "PATH_TO_BE_CONFIGURED" to find the fields that
@@ -53,7 +53,8 @@
         num_layers_before_predictor: 0
         use_dropout: false
         dropout_keep_probability: 0.8
-        kernel_size: 1
+        kernel_size: 3
+        use_depthwise: true
         box_code_size: 4
         apply_sigmoid_to_scores: false
         conv_hyperparams {
@@ -83,6 +84,7 @@
       type: 'ssd_mobilenet_v1'
       min_depth: 16
       depth_multiplier: 1.0
+      use_depthwise: true
       conv_hyperparams {
         activation: RELU_6,
         regularizer {

```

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