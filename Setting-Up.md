# Setting Up
Follow each step in top-down order!

# Setting Up Your Environment

1. Clone / Download the repository via any of the options provided by GitHub.
   <img width="991" height="652" alt="image" src="https://github.com/user-attachments/assets/28cd1209-7cba-48be-8720-6209e63b7e6a" />

2. Install [Python 3.10+](https://www.python.org/downloads/)
   - It is important to Add to PATH when you are installing Python. (You can check by running this command in your terminal python --v)
   
   
     <img width="742" height="593" alt="image" src="https://github.com/user-attachments/assets/2fb57eba-43b3-443c-a267-d19edce4545d" />

# Server Setup
1. Open the ``Spirit-PTCGO/`` in your IDE/Editor of choice

2. Run ``./run.bat`` file and your server should automatically start generating bundles and any other process that is required to get the server to run.
   - If you are on Linux/MacOS SpiritPTCGO also provides a ``./run.sh`` file you can run instead.

3. You know you are done when the server outputs: ``INFO - [TCP] Server listening on ('0.0.0.0', 39389)``

4. Navigate to your PTCGO installation folder and find the ``Pokemon Trading Card Game Online_Data\cake.cfg`` file.
   
   Edit the file to point the ``hostname``, ``versionURL``, and ``assetURL`` to your local machine:
   ```cfg
   hostname=127.0.0.1
   versionURL=http://127.0.0.1:8000/
   assetURL=http://127.0.0.1:8000/
   ```

5. Run the ``Pokemon Trading Card Game Online.exe`` !!

> (Optional) If you would like to do all the steps that ``run.bat`` command does manually, see [instructions here](https://github.com/Bratah123/Spirit-PTCGO#environment-setup)