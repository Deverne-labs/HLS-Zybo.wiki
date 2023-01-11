# Zero-lab-1
Welcome to this lab in which you will learn how to create a pattern generator ; the one o' one IP for image processing.
It is a fairly common IP to use in order to evaluate other image processing IP response to different kind of stimulus.

It's a fairly simple IP perfect for starting point.

## Step 1 : System design

In this design we create an IP that generates a video data stream with an arbitrary resolution.
To this end, we plan to instanciate 
- two input registers to handle width and height values of image
- one output stream, we will use an AXI4-stream standard
- a start control signal
- a done and ready status signals 

design synoptic is given below 

<p align="center"><img src="./doc/lab1/lab1-synoptic.png"></p>


## Step 2 : Dataflow development

Start Vitis HLS and create a new project under HLS-Zybo/Zero-lab/lab1 named "pattern_generator"

<p align="center"><img src="./doc/lab1/1_create_project.png"></p>

In the next add tab add the provided design files located in the "src" folder

<p align="center"><img src="./doc/lab1/2_add_design_files.png"></p>

In the next add tab add the provided testbench file located in the "src" folder

<p align="center"><img src="./doc/lab1/3_add_tb_files.png"></p>

In the final tab select the target FPGA part

<p align="center"><img src="./doc/lab1/4_select_part.png
"></p>

Now the project is correctly configured you can explore the design source structure. We can see the IP interface list description in the main function located in pattern_generator.cpp, we offtenly call this function the "IP layout"

void PatternGeneratorUnit( Video_stream &stream_out, int width, int height){
	#pragma HLS INTERFACE axis port = stream_out
	#pragma HLS INTERFACE ap_stable port = width
	#pragma HLS INTERFACE ap_stable port = height
	PatternGenerator(stream_out, width, height);
}

The function right below :

void PatternGenerator(Video_stream &stream_out, int width, int height);

Is our actual IP, this is were the functional part is located. A double for loop encapsulate a serie of comparators. Depending on comparators output, the output value is defined.

Going back to the testbench file tb.cpp, we first define a call to our layout with a required arguments

	// DUT //
	PatternGeneratorUnit(stream_out, IMAGE_IN_W_o, IMAGE_IN_H_o);

In the final step, a AXI4 stream consummer model is created to extract the signal coming out of the pattern generator

	// AXI4 Stream consummer model
	for(int i=0; i < IMAGE_IN_H_o; i++) {
		for(int j=0; j < IMAGE_IN_W_o; j++) {
			stream_out >> video_elt_out;
			f_pattern_out << video_elt_out.data.range(7, 0) << " ";
		}
		f_pattern_out << endl;
	}
	return 0;

The output pattern will be stored in a image txt file which we will be able to print out using ImageJ




## Step 3 : Dataflow validation

## Step 4 : Gateware development

## Step 5 : Gateware validation