## Reference

[[homuler/MediaPipeUnityPlugin: Unity plugin to run MediaPipe graphs (github.com)](https://github.com/homuler/MediaPipeUnityPlugin)](https://github.com/homuler/MediaPipeUnityPlugin)

[[google/mediapipe: Cross-platform, customizable ML solutions for live and streaming media. (github.com)](https://github.com/google/mediapipe)](https://github.com/google/mediapipe)

## 修改Unity Mediapipe 加入自定義模型及Calculator

加入 手勢判斷模型(DNN) 到 mediapipe holistic 中 並與untiy mediapipe 連接

### Overview mediapipe graph

這個是 主要graph 修改自 google mediapipe 中 holistic_cpu.txt

![](https://github.com/z22756392z/ai111b/blob/main/Image/image-20230312004936285.png?raw=true)



在這其中主要修改的是以下[[mediapipe_graph.md · z22756392z/ai111b Wiki (github.com)](https://github.com/z22756392z/ai111b/wiki/mediapipe_graph.md)](https://github.com/z22756392z/ai111b/wiki/mediapipe_graph.md)

![image-20230312005003070](https://github.com/z22756392z/ai111b/blob/main/Image/image-20230312005003070.png?raw=true)

加入手勢判斷模型(DNN模型)

首先 要先有 holistic landmark cup 的輸出 左右手的 normalized_landmark_list 資料 ，才會進行以下的手勢判斷，在這之前以下calculators都不會有任何動作。  

有了左右手部的資料後，需要修改成合適的資料型態，Matrix，是 google mediapipe tflite converter calculator 其中一項ImageFrame，GpuBuffer，Matrix，可接受的資型態。 

再來才能餵給google mediaipipe tflite Inference calculator，而在這個calculator 他依據提供的模型位置，(在Unity中由於 發布成Build 每個人的路徑是會不一樣的，unity mediaipipe 有做了 與C++溝通 進行一些轉換)，載入對應的模型並輸出運算結果。

這個結果也需要資料型態的轉換，tflite tensors to float 轉成 vector<float> 的形式 ，當作其中一個 結果**機率** 輸出。

最後 Hand gesture calculator 只是單純依照最高的 **機率**，直接輸出對應的手勢字串結果，**手勢 **。



# Compile

為了讓 unity 使用 新的Graph ， 需要增加其他相依性，還有 新的calcualtor的cc檔。

在編譯之前需要知道的是，他們使用的

* 工具 bazel 
* 檔案總攬
* unity與google mediapipe 連接 ，讓中間的 google mediapipe 在執行狀態下溝通。

#### bazel

這同時是 編譯 google mediapipe 與 unity mediapipe轉接層的 工具。 可以說他像是管理檔案者一樣，包括 描述一個cc(cpp檔)他需要的相依性文件，不同檔案 txt , tflite, cc... 的 壓縮，轉移等等的操作。

例如在完成自定義的calculator cc 檔後 ， 我們需要在graph中引入他， 那麼是他，幫忙告訴這個graph檔 要在這裡這個位置找到你需要的檔案

##### 相依性描述

```
這是其中一項calculator (HolisticTrackingToRenderData)的相依性描述，在bazel BUILD中:

可以看到的是 在這裡 deps 有需多看起來路徑的字串，都是 "...:...." 這樣的形式。
":"之前的路徑是另一個bazel BUILD檔的位置
而在 ":" 之後的名稱是 在那個bazel BUILD裡有相同名稱 的另一個相依性描述

mediapipe_simple_subgraph(
    name = "holistic_tracking_to_render_data",
    graph = "holistic_tracking_to_render_data.pbtxt",
    register_as = "HolisticTrackingToRenderData",
    deps = [
        "//mediapipe/calculators/core:concatenate_proto_list_calculator",
        "//mediapipe/calculators/core:concatenate_vector_calculator",
        "//mediapipe/calculators/core:merge_calculator",
        "//mediapipe/calculators/core:split_proto_list_calculator",
        "//mediapipe/calculators/core:split_vector_calculator",
        "//mediapipe/calculators/util:detections_to_render_data_calculator",
        "//mediapipe/calculators/util:landmarks_to_render_data_calculator",
        "//mediapipe/calculators/util:rect_to_render_data_calculator",
        "//mediapipe/calculators/util:rect_to_render_scale_calculator",
        "//mediapipe/modules/holistic_landmark:hand_wrist_for_pose",
		"//mediapipe/calculators/core:hand_gesture_recgon_calculator",
		"//mediapipe/calculators/core:hand_gesture_parse_calculator",
		"//mediapipe/calculators/tflite:tflite_tensors_to_floats_calculator",
		"//mediapipe/calculators/tflite:tflite_inference_calculator",
		"//mediapipe/calculators/tflite:tflite_converter_calculator",
    ],
)

ex://mediapipe/calculators/core/BUILD裡

就可以找到相同名稱的 相依性描述
在這中我們可以一直以同樣的方法展開 中間是":"路徑的 相依性描述， bazel 就是利用這樣的方式，描述所有檔案的相依性。
這裡可以看到 "srcs = ["hand_gesture_recgon_calculator.cc"]," 這是 猜解到最後的來源檔，他就是那個需要其他相依性的檔案。
cc_library(
	name = "hand_gesture_recgon_calculator",
	srcs = ["hand_gesture_recgon_calculator.cc"],
	deps = [
		"//mediapipe/framework:calculator_framework",
	],
	alwayslink = 1,
)

cc_library(
	name = "hand_gesture_parse_calculator",
	srcs = ["hand_gesture_parse_calculator.cc"],
	deps = [
		"//mediapipe/framework:calculator_framework",
		"//mediapipe/framework/formats:landmark_cc_proto",
		"@eigen_archive//:eigen3",
	],
	alwayslink = 1,
)

展開部分相依性描述
mediapipe_simple_subgraph(
    name = "holistic_tracking_to_render_data",
    graph = "holistic_tracking_to_render_data.pbtxt",
    register_as = "HolisticTrackingToRenderData",
    deps = [
        "//mediapipe/calculators/core:concatenate_proto_list_calculator",
        "//mediapipe/calculators/core:concatenate_vector_calculator",
        "//mediapipe/calculators/core:merge_calculator",
        "//mediapipe/calculators/core:split_proto_list_calculator",
        "//mediapipe/calculators/core:split_vector_calculator",
        "//mediapipe/calculators/util:detections_to_render_data_calculator",
        "//mediapipe/calculators/util:landmarks_to_render_data_calculator",
        "//mediapipe/calculators/util:rect_to_render_data_calculator",
        "//mediapipe/calculators/util:rect_to_render_scale_calculator",
        "//mediapipe/modules/holistic_landmark:hand_wrist_for_pose",
		cc_library(
			name = "hand_gesture_recgon_calculator",
			srcs = ["hand_gesture_recgon_calculator.cc"],
			deps = [
				"//mediapipe/framework:calculator_framework",
			],
			alwayslink = 1,
		)

		cc_library(
			name = "hand_gesture_parse_calculator",
			srcs = ["hand_gesture_parse_calculator.cc"],
			deps = [
				"//mediapipe/framework:calculator_framework",
				"//mediapipe/framework/formats:landmark_cc_proto",
				"@eigen_archive//:eigen3",
			],
			alwayslink = 1,
		)
		"//mediapipe/calculators/tflite:tflite_tensors_to_floats_calculator",
		"//mediapipe/calculators/tflite:tflite_inference_calculator",
		"//mediapipe/calculators/tflite:tflite_converter_calculator",
    ],
)
```

##### 檔案操作

```
這個是把 mediapipe 的 tflite 的檔案 直接改名成 bytes檔案 供 unity mediapipe 插建使用
及壓縮複製到移動檔案 給unity使用

此上面的動作是 google mediapipe與unity轉接層的工作 之後稱為 mediapipe api 因為這是我們使用的最上端unity 與 google mediapipe的工作端口

def copy_file(name, src, out):
    native.genrule(
        name = name,
        srcs = [src],
        outs = [out],
        cmd = "cp $< $@",
    )

def pkg_asset(name, srcs = [], **kwargs):
    """Package MediaPipe assets

    This task renames asset files so that they can be added to an AssetBundle (e.g. x.tflte -> x.bytes) and zip them.

    Args:
      name: the name of the output zip file
      srcs: files to be packaged
      **kwargs: other arguments for pkg_zip
    """

    rename_target = "normalize_%s_exts" % name
    _normalize_exts(name = rename_target, srcs = srcs)

    pkg_zip(
        name = name,
        srcs = [":" + rename_target],
        **kwargs
    )

def _normalize_exts_impl(ctx):
    output_files = []

    for src in ctx.files.srcs:
        ext = "bytes" if src.extension in ctx.attr.bytes_exts else ("txt" if src.extension in ctx.attr.txt_exts else src.extension)

        if ext == src.extension:
            output_files.append(src)
        else:
            dest = ctx.actions.declare_file(src.path[:-1 * len(src.extension)] + ext)
            ctx.actions.run_shell(
                inputs = [src],
                outputs = [dest],
                arguments = [src.path, dest.path],
                command = "test $1 != $2 && cp $1 $2",
                progress_message = "Copying {} to {}...".format(src.path, dest.path),
            )
            output_files.append(dest)

    return [
        DefaultInfo(files = depset(output_files)),
    ]

_normalize_exts = rule(
    implementation = _normalize_exts_impl,
    attrs = {
        "srcs": attr.label_list(allow_files = True),
        "bytes_exts": attr.string_list(default = ["binarypb", "jpg", "png", "tflite", "uuu"]),
        "txt_exts": attr.string_list(default = ["pbtxt"]),
    },
)

```



#### 檔案總攬

`\MediaPipeUnityPlugin\bazel-mediapipeunityplugin`裡有著我們主要需要編譯的檔案

![image-20230312135116849](https://github.com/z22756392z/ai111b/blob/main/Image/image-20230312135116849.png?raw=true)

`bazel-out` 是bazel編譯後的結果存放地，之後會再用bazel 移動到 外層給unity使用 ex:`Packages\com.github.homuler.mediapipe\`

`external` 對於 untiy mediapipe 插建而言，額外需要的套件 其中 包括 google mediapipe，數學，繪圖套件等等

![image-20230312142412608](https://github.com/z22756392z/ai111b/blob/main/Image/image-20230312142412608.png?raw=true)

`mediapipe_api` 是對於 unity mediaipipe 插建而言， 與 google mediapipe 溝通的方式，其中包括 前處理 像是自動生成C# script 給unity使用 以及給 編譯mediapipe dll 給 unity 使用， unity會呼叫dll的函式，而dll 還傳資料 ex: pointer address 例如是calculator的位置，packet的位置，graph的位置等等等，以達到在執行時與google mediapipe間接溝通。



```mermaid
graph
	unity_mediapipe_plugin --> mediapipe_api 
	--> unity_mediapipe_plugin
	google_mediapipe --> mediapipe_api
	--> google_mediapipe
	
```

 

#### unity與 google mediapipe  連接

---

##### 參考:

[[Home · homuler/MediaPipeUnityPlugin Wiki (github.com)](https://github.com/homuler/MediaPipeUnityPlugin/wiki)](https://github.com/homuler/MediaPipeUnityPlugin/wiki)

ResoureManager:[[reference custom tflite model from inside graph definition · Issue #632 · homuler/MediaPipeUnityPlugin (github.com)](https://github.com/homuler/MediaPipeUnityPlugin/issues/632)](https://github.com/homuler/MediaPipeUnityPlugin/issues/632)

----

就如剛剛提到的是使用 主要是`mediapipe_api dll` 完成的。

在這裡由於 unity是將會發布成另一個BUILD檔，所以許多路徑和設定是會跑掉的，而這點是由 unity mediapipe plugin package 及 mediapipe_api 共同處理的。



unity在跑 graph 之前會將所有的 calcualtor ， packet ...先利用 mediapipe api dll 呼叫google mediapipe創建好物件在 回傳 他的指標位置

```
   #以float packet 創建初始化為例
   #這是在unity mediapipe plugin(MediaPipeUnityPlugin\Packages\com.github.homuler.mediapipe\Runtime\Scripts\PInvoke\NativeMethods\Framework\Packet_Unsafe.cs)中的函式，他透過 dll 呼叫在 mediapipe api 的函式 賦予值並回傳 packet 位置
   #
    [DllImport(MediaPipeLibrary, ExactSpelling = true)]
    public static extern MpReturnCode mp__MakeFloatPacket__f(float value, out IntPtr packet);
    
   #這裡是在mediapipe api中(MediaPipeUnityPlugin\bazel-mediapipeunityplugin\mediapipe_api\framework)，可以看到他再呼叫 google mediapipe的函式
    MpReturnCode mp__MakeFloatPacket__f(float value, mediapipe::Packet** packet_out) {
  		TRY
    		*packet_out = new mediapipe::Packet{mediapipe::MakePacket<float>(value)};
    		RETURN_CODE(MpReturnCode::Success);
  		CATCH_EXCEPTION
	}

```

有了指標位置後， 之後從unity中給予相對應的指標到mediapipe api 中就可以拿到 對應類型，資料的值





而模型就如剛剛提到由於路徑將會與原本只有google mediapipe的環境 不一樣，所以 ResoureManager 將會被使用(詳見[[reference custom tflite model from inside graph definition · Issue #632 · homuler/MediaPipeUnityPlugin (github.com)](https://github.com/homuler/MediaPipeUnityPlugin/issues/632)](https://github.com/homuler/MediaPipeUnityPlugin/issues/632)) 

他是如何知道 我們將會使用什麼模型呢? 這個就是使用unity mediapipe plugin的LocalResourceManager 的其中一個函式 PrepareAssetsAsync做的，他依照我們提供名稱在 StreamAsset中尋找，再另外複製到 unity persistentdatapath每個使用者`%Appdata%`中，這樣unity就可以統一在同一個路徑使用他。 如果之後在graph中遇到需要的資料的話，他會到unity persistentdatapath尋找，所以graph中模型的輸入路徑事實上不重要，重要的只要他有在StreamAsset中，以及名子一樣就好。

EX: 當graph 跑到 unity

```
node 
{
  calculator: "TfLiteInferenceCalculator"
  input_stream: "TENSORS:landmark_tensor"
  output_stream: "TENSORS:tensor_features"
  options: 
  {
    [mediapipe.TfLiteInferenceCalculatorOptions.ext] 
    {
      model_path: "mediapipe/modules/dnn.bytes"
    }
  }
}
```

這裡 model_path "mediapipe/modules" 將會被去掉， 並在到 unity persistentdatapath 中尋找已經先用前置處理複製好dnn.bytes的檔案





# Calculators

#### Hand_gesture_parse_calculator

這個 calculator 主要是用來 從HolisticLandmarkCpu calculator出來的 左右手部Normalized landmark 的資料 進行轉換成 適合可以轉成Tflite輸入資料的Matrix

```c++
#include "mediapipe/framework/calculator_framework.h"
#include "mediapipe/framework/formats/landmark.pb.h"
#include "mediapipe/framework/formats/matrix.h"
#include "mediapipe/framework/port/logging.h"

#include <string.h>
#include <vector>

namespace mediapipe{

class ParseCalculator : public CalculatorBase {
	
public:
  ParseCalculator() {}

  ~ParseCalculator() override {}

  static ::mediapipe::Status GetContract(CalculatorContract* cc){
    cc->Inputs().Tag("LEFT_HAND_LANDMARKS").Set<NormalizedLandmarkList>();
    cc->Inputs().Tag("RIGHT_HAND_LANDMARKS").Set<NormalizedLandmarkList>();
    cc->Outputs().Tag("MATRIX").Set<Matrix>();
    return ::mediapipe::OkStatus();
  }

  ::mediapipe::Status Open(CalculatorContext* cc) override {
    return ::mediapipe::OkStatus();
  }

  ::mediapipe::Status Process(CalculatorContext* cc) override {
	  
    // Check if the input packets are null
    if (cc->Inputs().Tag("LEFT_HAND_LANDMARKS").IsEmpty() &&
        cc->Inputs().Tag("RIGHT_HAND_LANDMARKS").IsEmpty()) {
		return ::mediapipe::UnknownError("Input packets are null");
    }
	
    Matrix output_matrix(21 * 2 * 2,1);

	int count = 0;
	if(!cc->Inputs().Tag("LEFT_HAND_LANDMARKS").IsEmpty()){
		const NormalizedLandmarkList& left_hand_landmarks =
			cc->Inputs().Tag("LEFT_HAND_LANDMARKS").Get<NormalizedLandmarkList>();

		for (int i = 0; i < left_hand_landmarks.landmark_size(); i++) {
			const NormalizedLandmark& landmark = left_hand_landmarks.landmark(i);
			output_matrix(count) = landmark.x();
			output_matrix(count+1) = landmark.y();
			count += 2;
		}
	}
	
	if(!cc->Inputs().Tag("RIGHT_HAND_LANDMARKS").IsEmpty()){
		const NormalizedLandmarkList& right_hand_landmarks =
			cc->Inputs().Tag("RIGHT_HAND_LANDMARKS").Get<NormalizedLandmarkList>();
			
		for (int i = 0; i < right_hand_landmarks.landmark_size(); i++) {
			const NormalizedLandmark& landmark = right_hand_landmarks.landmark(i);
			output_matrix(count) = landmark.x();
			output_matrix(count+1) = landmark.y();
			count += 2;
		}
	}
    cc->Outputs()
        .Tag("MATRIX")
        .AddPacket(MakePacket<Matrix>(output_matrix).At(cc->InputTimestamp()));
    
    return ::mediapipe::OkStatus();
  }

  ::mediapipe::Status Close(CalculatorContext* cc) override {
    return ::mediapipe::OkStatus();
  }

};

REGISTER_CALCULATOR(ParseCalculator);

}  // namespace mediapipe

```

#### TfLiteConverterCalculator

將剛剛輸入的 Matrix 再轉成 Tflite給模型吃的形式

[[mediapipe/tflite_converter_calculator.cc at master · google/mediapipe · GitHub](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/tflite/tflite_converter_calculator.cc)](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/tflite/tflite_converter_calculator.cc)

#### TfLiteInferenceCalculator

加仔模型並輸入資料 輸出模型結果

[[mediapipe/tflite_inference_calculator.cc at master · google/mediapipe · GitHub](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/tflite/tflite_inference_calculator.cc)](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/tflite/tflite_inference_calculator.cc)



#### Hand gesture recgon calculator

這個只是依照dnn模型的輸出，輸出最高的可能向的手式字串

```cpp
#include "mediapipe/framework/calculator_framework.h"

#include <string.h>
#include <vector>

namespace mediapipe{

class HandGestureCalculator: public CalculatorBase {
	
public:

HandGestureCalculator(){};

~HandGestureCalculator(){};

static ::mediapipe::Status GetContract(CalculatorContract* cc){
	cc->Inputs().Tag("FLOATS").Set<std::vector<float>>();
	cc->Outputs().Tag("STRING").Set<std::string>();
return ::mediapipe::OkStatus();

}

::mediapipe::Status Open(CalculatorContext* cc){
	return ::mediapipe::OkStatus();

}

::mediapipe::Status Process(CalculatorContext* cc){
	const std::vector<float>& probabilities = cc->Inputs().Tag("FLOATS").Get<std::vector<float>>();
    // Find the index of the maximum probability.
    int max_index = 0;
    float max_probability = probabilities[0];
    for (int i = 1; i < probabilities.size(); ++i) {
		
      if (probabilities[i] > max_probability) {
        max_index = i;
        max_probability = probabilities[i];
      }
    }
	
	// Create a new packet with the output string and add it to the output stream.
    std::string output_string;
    switch (max_index) {
      case 0:
        output_string = "cancel";
        break;
      case 1:
        output_string = "choose";
        break;
      case 2:
        output_string = "menu";
        break;
      default:
        output_string = "else";
        break;
	}
	
	cc->Outputs().Tag("STRING").AddPacket(MakePacket<std::string>(output_string).At(cc->InputTimestamp()));
return ::mediapipe::OkStatus();

}

::mediapipe::Status Close(CalculatorContext* cc){
return ::mediapipe::OkStatus();

}

};

REGISTER_CALCULATOR(HandGestureCalculator);


}
```