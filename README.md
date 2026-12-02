# gaussian-splatting-thesis
In collaboration with RISE and LTH, this thesis will investigate whether Gaussian Splatting can offer more efficient real-time 3D reconstruction compared to existing methods.

Gaussian Splatting is a fairly new concept (2023), in which one represents a 3D environment using Gaussian distributions to represent the environment. A Gaussian in a 3D-environment has multiple edibable parameters, such as the distribution's position, rotation, shape, colour and opacity. Using an initial 3D-point reconstruction, the acquired sparse points can be used as a base for the Gaussian's positionings, one then "splats" (projects) the Gaussians into the cameras used for training and compares the resulting images with their true images respectively. The Gaussians may be removed, or multiplied and have their parameters optimized and updated, in a training environment, to minimize the loss between their splats and the true image. After the process the Gaussians are expected to offer a good approximation of the environment's appearance.

The environment for test and training data will revolve around forests, where the focus is to improve vehicle's perception of depth of it's surroundings. Hence, we are in need of real-time rendering while having limited computational resources. The thesis will look into efficient algorithms for faster processing, removal of Gaussians for less memory constraints without too negatively affecting the reconstruction, (maybe some mathematical approaches? introducing time? deep dives into the cameras for some numerical magic/investigating 3D-points?) and improvement/evaluation of depth perception in the obtained reconstruction.

Proposal:
https://ianmarsh.org/past-students/thesis-proposal-gaussian-splats/
