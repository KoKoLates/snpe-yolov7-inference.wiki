### Convert `*.pt`
In this part, we could just use the [export tool](https://github.com/WongKinYiu/yolov7?tab=readme-ov-file#export) from the yolov7. 

- `$ python export.py --weights yolov7.pt --grid --simplify --img-size 640 640`
- note that the `--end2end` operation is not support in qualcomm snpe, thus we didn’t apply it.

In the export process, on line 159, it is important to set the **`opset_version`** to 11.

![image](https://github.com/KoKoLates/snpe-yolov7-inference/blob/main/images/export.png)

It is recommended to install ONNX before proceeding. Qualcomm specifically requires ONNX version 1.6.0. However, it is advised to install version `1.8.1` of ONNX, as it might provide better compatibility. This version should be suitable for converting YOLOv7 models.

### Convert `*.onnx`
Model conversion itself is not complex because the model simply represents a sequence of operations. However, different frameworks, often driven by distinct specifications and implementations due to various hardware platforms, necessitate model conversion between them. This process is typically facilitated using the **Open Neural Network Exchange (ONNX) format.**

In such cases, it is necessary to troubleshoot by examining the network layers to identify the unsupported operations. The conversion failure logs also provide useful hints and information to assist in resolving these issues.

* [SNPE support operation](https://developer.qualcomm.com/sites/default/files/docs/snpe/supported_onnx_ops.html)
* [SNPE support network layers](https://developer.qualcomm.com/sites/default/files/docs/snpe/network_layers.html)

<br>

- `$ snpe-onnx-to-dlc --input_network yolov7.onnx --output_path yolov7.dlc`
- Assuming the use of official pre-trained models, if there are a series of WARNING logs during the conversion

![image](https://github.com/KoKoLates/snpe-yolov7-inference/blob/main/images/loggin_warning.png)

1. `WARNING_OP_VERSION_NOT_SUPPORTED`：can ignore
2. `RuntimeWarning：error_message=is not support in AIP`：can ignore
    
    The reason is that AIP (Assisted Input Preparation) supports only 4D input and output sizes for, while the dimensions of the current layers are 5D. Layers that are not supported by the runtime will be fallbacked to run on the CPU. Therefore, this should not impact the forward inference process.
    

Using [Netron](https://netron.app/) to analyze the exported ONNX model, you can observe that the unsupported layers are treated as part of the post-processing for forward inference.

![image](https://github.com/KoKoLates/snpe-yolov7-inference/blob/main/images/netron.png)

From the information obtained after the Reshape operation, it is observed that the output becomes 5 dimensional. Therefore, the goal is to split the output before Reshape, specifically at the output of the Convolutional layer. Referring to the table on the right, you mentioned that the name of the Convolutional layer is `Conv_296` and the output's name is `489`There are also two adjacent nodes, and you can obtain their names as well. Remembering the name of the Convolutional layer is important for future reference.

Now, you can proceed with the conversion of the `*.dlc` file.

- `$ snpe-onnx-to-dlc --input_network yolov7.onnx --output_path yolov7.dlc --out_node 489 --out_node 524 --out_node 559`
