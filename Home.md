Welcome to the DimmiLitho wiki!

# DimmiLitho V0.0
1. First commit

# DimmiLitho V0.x
1. use svds (sparse svd) instead of svd for TCC decomposition
2. calculate Aerial Image in frequency domain first, then transfer to spatial domain, speed gets much faster. original image.calAI() function degraded to image.calAIold()
3. update fft with pyfftw in place with numpy.fft