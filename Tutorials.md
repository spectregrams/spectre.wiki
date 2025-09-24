## Contents

- [Recording a spectrogram](#recording-a-spectrogram)
- [Adding support for a new receiver](#adding-support-for-a-new-receiver)


## Recording a spectrogram

In this tutorial, we'll use the _Spectre_ command line interface (CLI) tool to record and visualise spectrogram data. The program is receiver-agnostic, and we can use the same basic commands to capture data from any receiver.

> **Note:** No extra hardware is required to follow this tutorial.

1. **Explore supported receivers**  
   Start by listing the receivers supported by _Spectre_:  
   ```bash
   spectre get receivers
   ```
   <div>
     <img src="gifs/spectre_get_receivers.gif" width="90%" alt="Demo">
   </div>

   Each receiver supports different operating modes. For example, a receiver might collect I/Q samples at a fixed centre frequency, or sweep the centre frequency over a range to capture a wider spectrum. In this tutorial, we'll use the `signal_generator` receiver operating in the `cosine_wave` mode. To confirm this is an available operating mode, we can inspect the output of:  
   
   ```bash
   spectre get modes --receiver signal_generator
   ```
   <div>
     <img src="gifs/spectre_get_modes.gif" width="90%" alt="Demo">
   </div>
   
2. **Create a capture config**  
   Next, we'll create a configuration file which describes what data we want to capture:  
   ```bash
   spectre create capture-config --receiver signal_generator \
                                 --mode cosine_wave \
                                 --tag my-config
   ```
   <div>
     <img src="gifs/spectre_create_capture_config.gif" width="90%" alt="Demo">
   </div>

   The `--tag` flag provides a unique identifier. We didn't ask for any parameters in particular, so it gets created with sensible defaults.
   
   To verify that the capture config has been created:     
   ```bash
   spectre get capture-configs
   ```
   <div>
     <img src="gifs/spectre_get_capture_configs.gif" width="90%" alt="Demo">
   </div>

   Then, we can read its contents:  
   ```bash
   spectre get capture-config --tag my-config
   ```
   <div>
     <img src="gifs/spectre_get_capture_config.gif" width="90%" alt="Demo">
   </div>

   For more detail about what each parameter means, and the values it can take, we can inspect the corresponding capture template:   
   ```bash
   spectre get capture-template --receiver signal_generator \
                                --mode cosine_wave
   ```
   <div>
     <img src="gifs/spectre_get_capture_template.gif" width="90%" alt="Demo">
   </div>

5. **Update the capture config**  
   Once the capture config is created, we can customise the parameters. To increase the amplitude of the cosine wave:   
   ```bash
   spectre update capture-config --tag my-config \
                                 --param amplitude=3.0
   ```
   <div>
     <img src="gifs/spectre_update_capture_config_good.gif" width="90%" alt="Demo">
   </div>

   _Spectre_ performs some sanity checks to ensure the capture config parameters are valid. This helps prevent undefined behaviour. To test this, try
   and update the sample rate to be negative:  
   ```bash
   spectre update capture-config --tag my-config \
                                 --param sample_rate=-100
   ```
   <div>
     <img src="gifs/spectre_update_capture_config_bad.gif" width="90%" alt="Demo">
   </div>

6. **Recording I/Q samples**  
   We're ready to start capturing data. To record I/Q samples, run:  
   ```bash
   spectre start capture --tag my-config \
                         --seconds 10
   ```
   <div>
     <img src="gifs/spectre_start_capture.gif" width="90%" alt="Demo">
   </div>

   This will hang for the duration of the capture. In this case, the `--tag` flag indicates which capture config we want to use. Once complete, view the newly created data files:  
   ```bash
   spectre get batch-files
   ```
   <div>
     <img src="gifs/spectre_get_batch_files.gif" width="90%" alt="Demo">
   </div>

   The files with the `.bin` extension are binary files containing the raw 64-bit complex I/Q samples. The files with the `.hdr` extension are binary files containing metadata about the raw I/Q samples.
   We can download any resources listed in the output, either by clicking the links, or by using `curl`. The commands can be chained in interesting ways. For example, to download the first available file containing the I/Q samples, we can run:  
   ```bash
   curl $(spectre get batch-files --tag my-config --extension bin | head -1) -o iq_samples.bin
   ```
   <div>
     <img src="gifs/curl_example.gif" width="90%" alt="Demo">
   </div>

7. **Recording spectrograms**  
   To record spectrograms, simply run:  
   ```bash
   spectre start session --tag my-config \
                         --seconds 10
   ```
   <div>
     <img src="gifs/spectre_start_session.gif" width="90%" alt="Demo">
   </div>

   This will hang for the duration of the session. Once complete, view the newly created data files:  
   ```bash
   spectre get batch-files --extension fits
   ```
   <div>
     <img src="gifs/spectre_get_batch_files_fits.gif" width="90%" alt="Demo">
   </div>

   Here, we have filtered for the spectrograms which are stored in the FITS file format. In this format, they cannot be directly visualised. To create an image of the spectrogram, use the command:  
   ```bash
   spectre create plot --tag my-config \
                       --obs-date 2025-07-05 \
                       --start-time 17:23:00 \
                       --end-time 17:24:00 
   ```
   > **Note:** We'll have to update the datetime flags according to the data we've collected.
   <div>
     <img src="gifs/spectre_create_plot.gif" width="90%" alt="Demo">
   </div>

   We should see two horizontal white stripes in the spectrogram:  

   <div>
     <img src="gallery/cosine_wave_spectrogram.png" width="90%" alt="Demo">
   </div>

8. **Next steps**  
   We can use the same basic commands to capture data from any receiver. Explore all the available commands, starting with:  
   ```bash
   spectre --help
   ```
    <div>
      <img src="gifs/spectre_help.gif" width="90%" alt="Demo">
    </div>

## Adding support for a new receiver
Coming soon 🚧

In the meantime, do refer to [this PR](https://github.com/jcfitzpatrick12/spectre-core/pull/57) and [this PR](https://github.com/jcfitzpatrick12/spectre/pull/175), where we provided support for the HackRF One with a fixed center frequency operating mode.