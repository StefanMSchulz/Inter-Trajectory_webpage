<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <a href="https://stefanmschulz.github.io/Inter-Trajectory_webpage">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/readme/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/readme/banner-light.svg">
      <img src="assets/readme/banner-light.svg" width="100%" alt="Exploiting Inter-Trajectory Redundancy for Compressing 4D Gaussian Splatting (VISAPP 2027)">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://stefanmschulz.github.io/Inter-Trajectory_webpage"><img src="https://img.shields.io/badge/Project-Page-0f766e?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjEwIi8%2BPHBhdGggZD0iTTEyIDJhMTQuNSAxNC41IDAgMCAwIDAgMjAgMTQuNSAxNC41IDAgMCAwIDAtMjAiLz48cGF0aCBkPSJNMiAxMmgyMCIvPjwvc3ZnPg%3D%3D&labelColor=161a1d" alt="Project page"></a>
  <a href="https://stefanmschulz.github.io/Inter-Trajectory_webpage"><img src="https://img.shields.io/badge/Paper-Soon-0f766e?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xNSAySDZhMiAyIDAgMCAwLTIgMnYxNmEyIDIgMCAwIDAgMiAyaDEyYTIgMiAwIDAgMCAyLTJWN1oiLz48cGF0aCBkPSJNMTQgMnY0YTIgMiAwIDAgMCAyIDJoNCIvPjxwYXRoIGQ9Ik0xNiAxM0g4Ii8%2BPHBhdGggZD0iTTE2IDE3SDgiLz48cGF0aCBkPSJNMTAgOUg4Ii8%2BPC9zdmc%2B&labelColor=161a1d" alt="Paper (soon)"></a>
  <a href="https://github.com/StefanMSchulz"><img src="https://img.shields.io/badge/Code-Soon-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161a1d" alt="Code on GitHub (soon)"></a>
</p>

<p align="center">
  Source of the project page for our VISAPP&nbsp;2027 paper.<br>
  A shared low-rank motion basis for the trajectories of explicit 4D Gaussian Splatting:<br>
  <b>22.8–33.9%</b> smaller bitstreams on N3V and <b>13.4–25.2%</b> on Technicolor, with no changes to the renderer.
</p>

<p align="center">
  <a href="https://stefanmschulz.github.io/Inter-Trajectory_webpage#method">
    <img src="assets/figures/overview.webp" width="80%" alt="Independent per-Gaussian trajectories factorized into a shared motion basis and per-Gaussian coefficients">
  </a>
  <br>
  <sub>Per-Gaussian trajectories factorized into a shared, PCA-initialized motion basis and per-Gaussian coefficients.</sub>
</p>
