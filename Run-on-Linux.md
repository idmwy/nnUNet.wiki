### List Environments

You can list all the available environments with:

     conda info --envs


### Activate an Environment

Before you can start using the environment you need to activate it:

     source activate my_nnUNet


(my_nnUNet) yuan@ewok07:/storage/yuan/MedARCode$


### Deactivate an Environment

If you are done working with the virtual environment you can deactivate it with:

      source deactivate

### Check the environment variables


     vim  /home/yuan/.bashrc


Once the file is open in a text editor, add the following lines to the bottom:

     export nnUNet_raw_data_base="/storage/yuan/MedARCode/nnUNet_raw_data_base"
     export nnUNet_preprocessed="/storage/yuan/MedARCode/nnUNet_preprocessed"
     export RESULTS_FOLDER="/storage/yuan/MedARCode/RESULTS_FOLDER"

In order to update .bashrc file:

     source ~/.bashrc

Once successfully set, you can verify that the path is set correctly by typing 
     
     echo $RESULTS_FOLDER 

and the correct folder should be printed.
     
     /storage/yuan/MedARCode/RESULTS_FOLDER


### Unzip the files

     tar -xvf Task05_Prostate.tar



## Example: inference with pretrained nnU-Net models
1. This is a step-by-step example on how to run inference with pretrained nnU-Net models on the Prostate dataset of the Medical Segemtnation Decathlon.

    Install nnU-Net by following the instructions here. Make sure to set all relevant paths, also see here. This step is necessary so that nnU-Net knows where to store trained models.

2. Download the Prostate dataset of the Medical Segmentation Decathlon from here. Then extract the archive to a destination of your choice.

3. We selected the Prostate dataset for this example because we have a utility script that converts the test data into the correct format.

Decathlon data come as 4D niftis. This is not compatible with nnU-Net (see dataset format specified here). Convert the Prostate dataset into the correct format with

     nnUNet_convert_decathlon_task -i Task05_Prostate

Note that Task05_Prostate must be the folder that has the three 'imagesTr', 'labelsTr', 'imagesTs' subfolders! The converted dataset can be found in  _$nnUNet_raw_data_base/nnUNet_raw_data_ ($nnUNet_raw_data_base is the folder for raw data that you specified during installation)

4. Download the pretrained model using this command:

      nnUNet_download_pretrained_model Task005_Prostate

5. The prostate dataset requires two image modalities as input. This is very much liKE RGB images have three color channels. nnU-Net recognizes modalities by the file ending: a single test case of the prostate dataset therefore consists of two files case_0000.nii.gz and case_0001.nii.gz. Each of these files is a 3D image. The file ending with 0000.nii.gz must always contain the T2 image and 0001.nii.gz the ADC image. Whenever you are using pretrained models, you can use

      nnUNet_print_pretrained_model_info Task005_Prostate

 