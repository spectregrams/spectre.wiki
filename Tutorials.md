## Contents

- [Recording a spectrogram](#recording-a-spectrogram)
- [Managing recordings and logs](#managing-recordings-and-logs)

## Recording a spectrogram

In this tutorial, we'll use the _Spectre_ command line interface (CLI) tool to record and visualise spectrogram data. The program is receiver-agnostic, and we can use the same basic commands to record data from any receiver.

> **Note:** No extra hardware is required to follow this tutorial.

1. **Explore supported receivers**  
   Start by listing the receivers supported by _Spectre_:  
   ```bash
   spectre get receivers
   ```

   Each receiver supports different operating modes. For example, a receiver might collect I/Q samples at a fixed centre frequency, or sweep the centre frequency over a range to capture a wider spectrum. In this tutorial, we'll use the `signal_generator` receiver operating in the `cosine_wave` mode. To confirm this is an available operating mode, we can inspect the output of:  
   
   ```bash
   spectre get modes --receiver signal_generator
   ```
   
2. **Create a config**  
   Next, we'll create a configuration file which describes what data we want to record:  
   ```bash
   spectre create config --receiver signal_generator \
                         --mode cosine_wave \
                         --tag my-config
   ```

   The `--tag` flag provides a unique identifier. We didn't ask for any parameters in particular, so it gets created with sensible defaults.
   
   To verify that the config has been created:     
   ```bash
   spectre get configs
   ```

   Then, we can read its contents:  
   ```bash
   spectre get config --tag my-config
   ```

   For more detail about what each parameter means, and the values it can take, we can inspect the corresponding model:   
   ```bash
   spectre get model --receiver signal_generator \
                     --mode cosine_wave
   ```

5. **Update the config**  
   Once the config is created, we can customise the parameters. To increase the amplitude of the cosine wave:   
   ```bash
   spectre update config --tag my-config \
                         --param amplitude=3.0
   ```

   _Spectre_ performs some sanity checks to ensure the config parameters are valid. This helps prevent undefined behaviour. To test this, try
   and update the sample rate to be negative:  
   ```bash
   spectre update config --tag my-config \
                         --param sample_rate=-100
   ```

6. **Recording signals**  
   We're ready to start capturing data. To record the signal, run:  
   ```bash
   spectre record signal --tag my-config \
                         --duration 10
   ```

   In this case, the `--tag` flag indicates which config we want to use. Once complete, view the newly created data files:  
   ```bash
   spectre get files
   ```

   Files with the `.fc32` extension are binary files containing interleaved single-precision complex samples (32 bits per component). We can download any resources listed in the output by clicking the links, using `curl` or using the `--export` flag on supported commands.

7. **Recording spectrograms**  
   To record spectrograms, simply run:  
   ```bash
   spectre record spectrograms --tag my-config \
                               --duration 10
   ```

   Once complete, view the newly created data files:  
   ```bash
   spectre get files --extension fits
   ```

   Here, we have filtered for the spectrograms which are stored in the FITS file format. In this format, they cannot be directly visualised.

   To create an image of the spectrogram, use the command:  
   ```bash
   spectre create plot --tag my-config \
                       --obs-date 2025-07-05 \
                       --start-time 17:23:00 \
                       --end-time 17:24:00 
   ```
   > **Note:** We'll need to update the datetime flags based on the data we've collected.
   
   Finally, export the files to your local filesystem:  

   ```bash
   spectre get files --export data/
   ```
   This will create a directory called `data` in your current working directory. Find the `png` file and view the spectrogram.

8. **Next steps**  
   We can use the same basic commands to record data from any receiver. Explore all the available commands, starting with:  
   ```bash
   spectre --help
   ```

## Managing recordings and logs

In this tutorial, we'll use the _Spectre_ command line interface (CLI) tool to start, track and stop recordings, and to inspect the logs they produce. As before, the commands are receiver-agnostic. We'll build on the config created in the [previous tutorial](#recording-a-spectrogram).

> **Note:** No extra hardware is required to follow this tutorial. If you have not already created the `my-config` config, follow steps 1–5 of the previous tutorial first.

1. **Starting recordings**  
   Recordings can be started in two ways. Without any extra flags, `spectre record` blocks until the recording finishes:
   ```bash
   spectre record signal --tag my-config \
                         --duration 10
   ```

   To leave a recording running in the background and return immediately, pass `--detach`:
   ```bash
   spectre record spectrograms --tag my-config \
                               --duration 60 \
                               --detach
   ```

   The CLI prints the endpoint of the newly-created recording resource. The final path segment is the recording identifier; note it down for the next steps.

2. **List recordings**  
   To see every persisted recording:
   ```bash
   spectre get recordings
   ```

   Each recording has a state: `running`, `completed` or `failed`. To filter, pass one or more `--state` flags:
   ```bash
   spectre get recordings --state running
   ```

   ```bash
   spectre get recordings --state completed --state failed
   ```

3. **Inspect a recording**  
   To read the metadata for a specific recording, along with the workers it spawned:
   ```bash
   spectre get recording --recording-id <id>
   ```

   Substitute `<id>` with the identifier printed in step 1 (or copied from the output of `spectre get recordings`).

4. **Stop an in-flight recording**  
   A running recording can be signalled to stop before its duration elapses:
   ```bash
   spectre update recording --recording-id <id> \
                            --request-stop
   ```

   The request is asynchronous. Poll `spectre get recording --recording-id <id>` until the state transitions away from `running`.

   > **Note:** When a recording is started _without_ `--detach`, pressing `Ctrl+C` sends the same stop request implicitly.

5. **Read worker logs**  
   Each recording delegates work to one or more workers, and each worker writes its own log file. To read a worker log by its parent recording:
   ```bash
   spectre get log --recording-id <id> \
                   --worker-name <name>
   ```

   Worker names appear under the `Workers:` section of `spectre get recording --recording-id <id>`.

6. **List and filter logs**  
   Logs are scoped either to the long-running `server` process or to a `worker` process spawned by a recording. To list every log file:
   ```bash
   spectre get logs
   ```

   To filter by scope:
   ```bash
   spectre get logs --process-type worker
   ```

   ```bash
   spectre get logs --process-type server
   ```

   Any log file can also be read directly by its file name:
   ```bash
   spectre get log -f <file-name>
   ```

7. **Delete recordings**  
   To delete a single recording (and stop it, if still running):
   ```bash
   spectre delete recording --recording-id <id>
   ```

   To delete recordings in bulk, filtered by state:
   ```bash
   spectre delete recordings --state completed --state failed
   ```

   > **Note:** `spectre delete recordings` requires at least one `--state` flag. Without it, nothing will be deleted.

8. **Next steps**  
   Explore all the available commands, starting with:
   ```bash
   spectre --help
   ```