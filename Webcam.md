Octoprint doesn't support tampering with the video feed as it just embeds the video feed into its UI directly.
So, to apply post-processing steps we need to do it in the UI itself.

**OR**

We can send processing snapshots from the backend to the frontend frame by frame.
Using the **octoprint.util.RepeatedTimer()**.


**Question**:<br>
What is the most efficient way to post-process the camera feed with some Augmented Reality stuff and then display it in the UI in real-time?

**Thoughts**:<br>
As far as I have read the documentation, there is no way to alter the camera feed before sending it to the UI (without touching the internal Octoprint code). So, the only way left is to post-process the camera feed in the frontend itself, but I think that is not a good idea as it will take the computation power of the end-user device, and I think that is not recommended.