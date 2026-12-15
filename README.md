# RT-CEG

PyTorch implementation of a residual temporal CNN–ESN–TinyGRU model for one-step electricity load forecasting, presented at IEEE ATEEC 2026. The model learns a correction to the last observed value from 12 consecutive samples. The ESN–GRU notebook provides a comparison model.

## Running the notebooks

1. Create a Python environment and run `python -m pip install -r requirements.txt`.
2. Place [House4.csv from the LUMS dataset](https://web.lums.edu.pk/~eig/CXyzsMgyXGpW1sBo) beside the notebooks. Keep the rows in time order.
3. Run `python -m jupyterlab` from this directory. Run all cells in `esn-gru.ipynb` first, then run `RTCEG.ipynb` in a separate kernel. Both notebooks use the same working directory.
4. The notebooks write predictions and metrics to CSV files and save NumPy archives for the comparison plots. Keep these generated files and the input dataset local.

Each notebook uses a chronological 80/20 split, training-only standardization, one training epoch and seed 42. The baseline uses a 64-unit reservoir and a 256-unit GRU. RT-CEG uses a 32-unit reservoir and a 64-unit GRU. Runtime depends on the device. Energy figures multiply runtime by an assumed constant 5 W.

[Conference presentation](https://www.youtube.com/watch?v=P6B9gDhMiwo)
