---
template: home.html
title: Home
hide:
  - navigation
  - toc
hero:
  title: MROSE
  tagline: Multi-Radar Inertial Odometry for 3D State Estimation using mmWave Imaging Radar
  video: videos/hero.mp4
  # `affiliation` numbers index `affiliations`, from 1.
  authors:
    - name: Jui-Te Huang
      link: https://huangjuite.github.io/
      affiliation: "1"
    - name: Ruoyang Xu
      link: https://cryptum169.github.io/
      affiliation: "1"
    - name: Akshay Hinduja
      affiliation: "1"
    - name: Michael Kaess
      link: https://www.cs.cmu.edu/~kaess/
      affiliation: "1"
  affiliations:
    - Robotics Institute, Carnegie Mellon University
  venue: IEEE International Conference on Robotics and Automation (ICRA), 2024
  buttons:
    - text: Read the paper
      link: https://arxiv.org/abs/2311.08608
      primary: true
    - text: IEEE Xplore
      link: https://ieeexplore.ieee.org/abstract/document/10611194
    - text: Code
      link: https://github.com/rpl-cmu/mrose
---

## Abstract { #abstract }

State estimation is a crucial component for the successful implementation of robotic systems, relying on sensors such as cameras, LiDAR, and IMUs. However, in real-world scenarios, the performance of these sensors is degraded by challenging environments, e.g. adverse weather conditions and low-light scenarios. The emerging 4D imaging radar technology is capable of providing robust perception in adverse conditions. Despite its potential, challenges remain for indoor settings where noisy radar data does not present clear geometric features. Moreover, disparities in radar data resolution and field of view (FOV) can lead to inaccurate measurements. While prior research has explored radar-inertial odometry based on Doppler velocity information, challenges remain for the estimation of 3D motion because of the discrepancy in the FOV and resolution of the radar sensor. In this paper, we address Doppler velocity measurement uncertainties. We present a method to optimize body frame velocity while managing Doppler velocity uncertainty. Based on our observations, we propose a dual imaging radar configuration to mitigate the challenge of discrepancy in radar data. To attain high-precision 3D state estimation, we introduce a strategy that seamlessly integrates radar data with a consumer-grade IMU sensor using fixed-lag smoothing optimization. Finally, we evaluate our approach using real-world 3D motion data.

## Video { #video }

<figure class="mr-video">
<iframe src="https://www.youtube-nocookie.com/embed/NSbzZhHe2zY" title="Multi-Radar Inertial Odometry for 3D State Estimation using mmWave Imaging Radar" loading="lazy" allow="encrypted-media; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</figure>

## Citation { #citation }

=== "BibTeX"

    ```bibtex
    @inproceedings{huang2024multi,
      title={Multi-radar inertial odometry for 3d state estimation using mmwave imaging radar},
      author={Huang, Jui-Te and Xu, Ruoyang and Hinduja, Akshay and Kaess, Michael},
      booktitle={2024 IEEE International Conference on Robotics and Automation (ICRA)},
      pages={12006--12012},
      year={2024},
      organization={IEEE}
    }
    ```

=== "Plain text"

    ``` { .text .ts-wrap }
    J.-T. Huang, R. Xu, A. Hinduja, and M. Kaess. Multi-Radar Inertial Odometry for 3D State Estimation using mmWave Imaging Radar. IEEE International Conference on Robotics and Automation (ICRA), pages 12006-12012, 2024.
    ```
