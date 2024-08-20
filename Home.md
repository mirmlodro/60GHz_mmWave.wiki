To create a detailed wiki page for your 60 GHz mmWave link setup, here's a template and structure that you can follow:

### **Title**: 60 GHz mmWave Link Setup with Sivers 60 GHz mmWave Kit and PlutoSDRs

---

#### **Overview**
This wiki page describes the setup and configuration of a 60 GHz mmWave communication link using the Sivers 60 GHz mmWave kit, PlutoSDRs, and a Windows 11 PC. The setup is primarily used for generating, transmitting, and analyzing intermediate frequency (IF) and baseband signals using the Eder software framework and MATLAB.

---

#### **Hardware Components**
1. **Sivers 60 GHz mmWave Kit**
   - Model: [Specify the model]
   - Purpose: High-frequency RF front-end for 60 GHz band communication.
   - Features: [List key features such as integrated antenna, power output, etc.]

2. **PlutoSDR (ADALM-PLUTO)**
   - Role: IF signal generation and transmission.
   - Specifications:
     - Frequency range: 325 MHz to 3.8 GHz
     - Sample rate: 61.44 MSPS
     - Channels: 1 Tx, 1 Rx
   - Connectivity: USB to the control PC.

3. **Windows 11 PC**
   - Purpose: Controls the Sivers 60 GHz kit using the Eder software framework.
   - Software Environment:
     - **MATLAB**: Used for generating baseband and IF signals.
     - **Eder Software Framework**: Provides control over the Sivers 60 GHz kit.

---

#### **Software Setup**
1. **MATLAB**
   - Purpose: 
     - Baseband and IF signal generation.
     - Signal processing and analysis.
   - Toolboxes: Signal Processing Toolbox, Communications Toolbox, etc.
   - Example Code Snippets:
     ```matlab
     % Example: Generating an IF signal in MATLAB
     fs = 1e6; % Sampling frequency
     t = 0:1/fs:1-1/fs;
     f_if = 140e6; % IF frequency
     if_signal = cos(2*pi*f_if*t);
     ```

2. **Eder Software Framework**
   - Purpose: 
     - Controls the Sivers 60 GHz mmWave kit for transmitting and receiving RF signals.
     - Configures transmission power, frequency, and other RF parameters.
   - Operating System: Windows 11
   - Key Commands:
     - Example: Setting transmission frequency:
       ```bash
       ./ederCtrl --set-frequency 60e9
       ```

---

#### **System Configuration**
1. **Connecting the Hardware**
   - Connect the PlutoSDRs to the Windows 11 PC via USB.
   - Interface the Sivers 60 GHz mmWave kit with the PlutoSDRs, ensuring proper RF cable connections.

2. **Software Configuration**
   - **Eder Framework**: Install and configure the Eder software on the Windows 11 PC.
   - **MATLAB**: Set up MATLAB scripts for generating and analyzing signals.

---

#### **Signal Generation and Transmission**
1. **Baseband Signal Generation (MATLAB)**
   - Design baseband signals (e.g., QPSK, QAM).
   - Example code:
     ```matlab
     % Generate QPSK baseband signal
     data = randi([0 3], 1000, 1);
     qpsk_signal = pskmod(data, 4, pi/4);
     ```

2. **IF Signal Generation (MATLAB)**
   - Upconvert the baseband signal to an IF suitable for the PlutoSDR.
   - Example code:
     ```matlab
     % Upconvert baseband to IF
     if_signal = qpsk_signal .* exp(1i*2*pi*f_if*t).';
     ```

3. **RF Transmission (Eder Framework)**
   - Use the Eder software to set the transmission frequency to 60 GHz and transmit the IF signal.
   - Commands:
     ```bash
     ./ederCtrl --set-frequency 60e9
     ./ederCtrl --transmit --data-path ./if_signal.bin
     ```

---

#### **Signal Reception and Analysis**
1. **Signal Reception**
   - Use the PlutoSDR to downconvert and capture the RF signal.
   - Save the received signal for analysis.

2. **Signal Processing (MATLAB)**
   - Demodulate and analyze the received signal.
   - Example analysis code:
     ```matlab
     % Demodulation of received signal
     received_signal = cos(2*pi*f_if*t + phase_shift); % Example
     demodulated_signal = pskdemod(received_signal, 4, pi/4);
     ```

---

#### **Troubleshooting**
- **Common Issues**:
  - Incorrect frequency setting: Ensure the Sivers kit and PlutoSDRs are set to the correct frequencies.
  - Signal distortion: Check connections and signal integrity.
  
- **Tips**:
  - Use a spectrum analyzer to verify signal transmission.
  - Monitor the IF and RF signal levels using the PlutoSDR.

---

#### **References**
- [Sivers 60 GHz mmWave Kit Documentation](https://www.sivers-semiconductors.com/)
- [PlutoSDR Documentation](https://wiki.analog.com/university/tools/pluto)
- [MATLAB Documentation](https://www.mathworks.com/help/)

---

This wiki page structure provides a comprehensive guide to setting up and working with a 60 GHz mmWave communication link using the specified hardware and software. It covers hardware connections, software setup, signal generation, and analysis, ensuring a clear understanding of each step involved.