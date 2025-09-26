FROM node:20-bullseye

# Install basic development tools
RUN apt update && apt install -y less man-db sudo

# Create the user
ARG USERNAME=nextjs-dev
ARG USER_UID=1001  # Changed from 1000 to 1001
ARG USER_GID=1001  # Using 1001 for both UID and GID

# Create the user and group with a different GID
RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME

# Ensure default `nextjs-dev` user has access to `sudo`
RUN echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME

# Switch to the non-root user
USER $USERNAME

# Set the default shell to bash
SHELL ["/bin/bash", "-c"]

# Set `DEVCONTAINER` environment variable to help with orientation
ENV DEVCONTAINER=true