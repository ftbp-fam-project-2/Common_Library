# Integrating .so Libraries for Serial Port Communication in Android

## Overview

This guide provides comprehensive instructions on integrating `.so` libraries (shared libraries) for serial port communication in Android applications using Android Studio. This tutorial focuses on setting up, loading, and using a serial port communication library (`libserialport.so`) in an Android project to interact with RFID readers over a serial port.

## Prerequisites

- **Android Studio**: Latest version recommended.
- **libserialport.so**: A shared library file that facilitates serial port communication.
- Basic knowledge of JNI (Java Native Interface) and Android development.

## Step-by-Step Guide

### 1. Setting Up the `.so` Library

1. **Directory Structure**: Place the `.so` file in the appropriate directory within your Android project:

   - The path should be: `/app/src/main/jniLibs/arm64-v8a/` for ARM64 architecture.
   - If you have multiple architectures (e.g., `armeabi-v7a`, `x86`), place the corresponding `.so` files in their respective directories.

   Example:

   ```
   /app/src/main/jniLibs/arm64-v8a/libserialport.so
   ```

2. **No Need for NDK**: If you are not compiling C code, there is no need to install or configure the NDK (Native Development Kit). Simply placing the `.so` file in the correct directory is sufficient.

### 2. Loading the `.so` Library

1. **LoadLibrary Method**: Use the `System.loadLibrary()` method in your Java code to load the shared library. Note the following:

   - **Library Naming**: The `loadLibrary` method assumes the `lib` prefix. So, if your library is named `libserialport.so`, call `System.loadLibrary("serialport");` (omit the `lib` prefix).
   - **Underscores in Library Name**: Avoid using underscores in the library name, as the linker may not support them.

2. **Code Example**:

   ```java
   public class SerialPortReader {
       static {
           // Load the shared library
           System.loadLibrary("serialport");
       }
       // Other methods and code...
   }
   ```

### 3. Accessing Serial Port Functions

1. **Serial Port API Package**: The serial port API files (e.g., `SerialPort.java`, `SerialPortFinder.java`) should be placed in a dedicated package, for example, `android_serialport_api`. 

2. **Java File Setup**:

   - Place `SerialPort.java` and `SerialPortFinder.java` in `/src/java/android_serialport_api/`.
   - Do **not** move them to your project package; they must reside in their default package to function correctly.

3. **Import the Package**:

   - Import the serial port API package in your Java code:

   ```java
   import android_serialport_api.*;
   ```

### 4. Using the Serial Port in Your Code

1. **Open the Serial Port**: Use the `SerialPort` class to open and configure the serial port.

2. **Reading and Writing Data**: Access the input and output streams to read from and write to the serial port.

3. **Threading**: Implement threading for continuous reading of data from the serial port to avoid blocking the main UI thread.

4. **Example Code**:

   ```java
   public class SerialPortReader {
       private SerialPort serialPort;
       private InputStream inStream;
       private OutputStream outStream;
       
       public void start() {
           try {
               // Define the serial port and baud rate
               File portLocation = new File("/dev/ttyHSL50");
               serialPort = new SerialPort(portLocation, 9600, 0);
               
               // Get input and output streams
               inStream = serialPort.getInputStream();
               outStream = serialPort.getOutputStream();
               
               // Example: Send bytes
               sendBytes();
               
           } catch (IOException e) {
               Log.e("SerialPort", "IOException while opening serial port: " + e.getMessage());
               e.printStackTrace();
           }
           
           // Start the thread to read data
           startThread();
       }
   
       private void sendBytes() {
           // Example: Send data to the serial port
           byte[] data = new byte[]{(byte) 0xFF, (byte) 0xAA, (byte) 0x64};
           try {
               outStream.write(data);
           } catch (IOException e) {
               e.printStackTrace();
           }
       }
   
       private void startThread() {
           // Thread for reading serial port data
           Thread readSerialDataThread = new Thread(new Runnable() {
               public void run() {
                   while (true) {
                       try {
                           int dataSize = inStream.available();
                           byte[] data = new byte[dataSize];
                           inStream.read(data);
                           processData(data);
                       } catch (IOException e) {
                           e.printStackTrace();
                       }
                   }
               }
           });
           readSerialDataThread.start();
       }
       
       private void processData(byte[] data) {
           // Process the data read from the serial port
       }
   }
   ```

### 5. Additional Notes

- **APK Inclusion**: Placing the `.so` file in `jniLibs` ensures that it is automatically included in the APK during the build process.
- **No Gradle Changes**: For recent versions of Android Studio and Gradle, there is no need to modify the Gradle build files to include the `.so` file.
- **Error Handling**: Use try-catch blocks to handle `IOException` and other potential errors during serial port communication.

## Troubleshooting

- **UnsatisfiedLinkError**: 
  - Ensure the `.so` file is correctly named (omit the `lib` prefix in `System.loadLibrary`).
  - Place the `.so` file in the correct architecture-specific directory (`arm64-v8a` in this case).
- **Cannot Find Methods**: Ensure the serial port API files (`SerialPort.java`, `SerialPortFinder.java`) are in their correct package (`android_serialport_api`) and imported correctly.

