# AAA
# An Improved Sand Cat Swarm Optimization Algorithm Incorporating Gold Exploration Strategy and Sparrow Alert Mechanism

This repository contains the source code for the GE-SA ISCSO algorithm and its applications in:
1.  **21 Benchmark Functions**
2.  **CEC2022 Test Suite**
3.  **Constrained Engineering Design Problems**
4.  **Photovoltaic (PV) Power Forecasting**

## 1. Operating Environment
* **MATLAB**: Version R2023b or higher is recommended.

## 2. 21 Benchmark Functions
This section tests the convergence performance of the algorithm on functions F1–F21.
* **Run Script**: 
    ```matlab
    Benchmarks_21_Functions/main.m
    ```
* **Output**: Best, Mean, and Std values for each function.

## 3. CEC2022 Test Suite
This section includes the CEC2022 benchmark functions for 10 dimensions (10D) and 20 dimensions (20D).
* **Run Scripts**:
    * **10D**: 
        ```matlab
        Benchmarks_CEC2022/10D/main_cec2022.m
        ```
    * **20D**: 
        ```matlab
        Benchmarks_CEC2022/20D/main_cec2022.m
        ```
* **Settings**: Each function runs independently 30 times.
* **Output**: Statistical metrics (Best, Mean, Std).

## 4. Engineering Design Optimization
This section applies the algorithm to solve 6 classic constrained engineering design problems.
* **Run Script**: 
    ```matlab
    Engineering optimization problems/main_engineering.m
    ```
* **Note**: Variable boundaries, objective functions, and penalty constraints are defined in `Engineering_Problems.m`.
* **Output**: The best fitness value and corresponding optimal design variables for each problem.

## 5. Photovoltaic Power Prediction
The GE-SA ISCSO algorithm is used to optimize the hyperparameters of an LSTM neural network. This test uses the **Sunny Day** scenario.
* **Run Script**: 
    ```matlab
    Photovoltaic power prediction/sun/main_pv_lstm.m
    ```
* **Output Metrics**: MAE, MSE, RMSE, NSE (Nash-Sutcliffe Efficiency), MAPE, and RRMSE.
* **Results**: Convergence curves, predicted values, and actual values will be saved to `GSSCSO-LSTM.mat`.
