## Contents

- [Supported receivers](#supported-receivers)
- [Supported platforms](#supported-platforms)
- [Quick start](#quick-start)
  - [Prerequisites](#prerequisites)
  - [Getting started](#getting-started)
  - [Check your receiver is connected](#check-your-receiver-is-connected)
  - [Streaming at high sample rates](#streaming-at-high-sample-rates)
  - [Run the CLI without Docker](#run-the-cli-without-docker)

## Supported receivers

_Spectre_ is powered by [GNU Radio](https://www.gnuradio.org/), and can support any receiver with a source block. If you have a receiver that isn't currently supported, [raise an issue](Contributing). If there's already an issue, feel free to leave a comment.

| Receiver         | Vendor                | Supported |
|------------------|-----------------------|:---------:|
| RSP1A            | SDRplay              |    ✅     |    ✅     |
| RSP1B            | SDRplay              |    ✅     |    ✅     |
| RSPduo           | SDRplay              |    ✅     |    ✅     |
| RSPdx            | SDRplay              |    ✅     |    ✅     |
| USRP B200mini    | Ettus Research       |    ✅     |    ✅     |
| USRP B200        | Ettus Research       |    ✅     |    ✅     |
| USRP B210        | Ettus Research       |    ✅     |    ✅     |
| USRP B205mini-i  | Ettus Research       |    ✅     |    ✅     |
| USRP B206mini    | Ettus Research       |    ✅     |    ✅     |
| HackRF One       | Great Scott Gadgets  |    ✅     |    ✅     |
| HackRF Pro       | Great Scott Gadgets  |    ✅     |    ✅     |
| RTL-SDR          | RTL-SDR              |    ✅     |    ✅     |
| RX-888 MK II     | Open-source          |    ✅     |    ✅     |

If you're new to _Spectre_ and don't have a supported receiver yet, don't worry. You can explore the program using the built-in `signal_generator` receiver, which works without any extra hardware.

> **Note:** SDRplay clones (i.e., unofficially produced copies of SDRplay receivers) will likely not work with _Spectre_ as they are not compatible with the official SDRplay API.  

## Supported platforms

_Spectre_ is expected to be compatible with most Linux distributions and offers multi-arch support. The following platforms have been verified:

| Architecture | OS                                                          |
|--------------|-------------------------------------------------------------|
| amd64        | Ubuntu Desktop (22.04)                                      |
| arm64        | Ubuntu Desktop (22.04)                                      |
| arm64        | Raspberry Pi OS (Desktop)                                   |
| arm64        | Raspberry Pi OS  (Lite)                                      |

If you're having trouble on your platform or device, [raise an issue](Contributing).

> **Note:** macOS compatibility will be explored in the future.

## Quick start 

### **Prerequisites**
To get going, you'll need the following installed on your machine:  
| Prerequisite | Do I Already Have It? |
|--------------|-----------------------|
| [**Docker Engine**](https://docs.docker.com/engine/install/) | Run `docker --version` |
| [**Docker Compose**](https://docs.docker.com/compose/) | Run `docker compose --help` |
| [**Git**](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) | Run `git --version` |

### **Getting started**

1. **Clone the repository**  
   Clone the GitHub repository and navigate to its root directory:  
   ```bash
   git clone https://github.com/spectregrams/spectre.git && cd spectre
   ```

2. **Configure your host**  
   Set up targeted USB permissions for _Spectre_, and initialise environment variables, with sensible defaults:  
   ```bash
   chmod +x setup.sh && sudo ./setup.sh
   ```
   This is __required__ to run the backend server as a non-root user, which is the default behaviour.

3. **Start the containers**  
   Ensure any receivers are connected, then create and run the containers in the background:  
   ```bash
   docker compose up --detach
   ```
   > **Optional:** Omit the `--detach` flag, if you'd like to run them in the foreground. Everything works the same, but you'll have to open a new terminal tab for the next steps.

4. **Set up the CLI**  
   See [Run the CLI without Docker](#run-the-cli-without-docker) or set up the following alias:    
   ```bash
   alias spectre='docker exec spectre-cli spectre'
   ```

5. **Good to go!**  
   Verify everything is up and running with:    
   ```bash
   spectre --help
   ```
   
### **Check your receiver is connected**  
If you have a physical receiver connected, first find the name of your receiver:  

```bash
spectre get receivers
```

Then, check it's detected:  

```bash
spectre get receiver --receiver <receiver>
```

If this is the first time you're running the containers since plugging in the device, it may not be detected. Ensure the receiver is still connected, then restart the program:   
   ```bash
   docker compose restart
   ```
### **Streaming at high sample rates** 
When streaming at high sample rates, you may wish to disable Linux’s per-device USB buffer-memory limit with:  
```bash
echo 0 | sudo tee /sys/module/usbcore/parameters/usbfs_memory_mb
```

### **Run the CLI without Docker**
1. **Create and activate a Python virtual environment**  
   Create and activate a Python virtual environment dedicated for the `spectre-cli`:  
   ```bash
   python3 -m venv ./.venv && . ./.venv/bin/activate
   ```
2. **Install the dependencies**  
   Install the dependencies into the newly activated virtual environment.:  
   ```bash
   pip install ./cli
   ```

3. **Remove the existing alias**:  
   Remove any existing alias to prevent shadowing:  
   ```bash
   unalias spectre
   ```

4. **Good to go!**  
   Verify everything is up and running with:      
   ```bash
   spectre --help
   ```