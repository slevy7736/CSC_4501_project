## How to Run

The file structure included in the submission ZIP is not directly compatible with the project's execution paths. To run the project, extract the ZIP file to a location on your computer (the Desktop is recommended).

1. Open a terminal.
2. Navigate into the extracted project folder.
3. Navigate into the `src` folder.
4. Run the following command:

   ```bash
   python quantumnet.py --topology ../data/topology.json \
       --output ../outputs/student_run \
       --requests 500 --seed 42
   ```

5. Press Enter to start the simulation.

   The simulation results will be saved to `outputs/student_run`.
