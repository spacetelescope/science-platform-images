# ================ vvvvv Generic Image vvvvv ==================

# If the image (jupyter/scipy-notebook) exists locally it will be used,
# otherwise the latest from https://hub.docker.com/_/buildpack-deps will be used

ARG BASE_IMAGE=spacetelescope/minimal-notebook:latest
FROM ${BASE_IMAGE}

SHELL ["/bin/bash", "--login", "-c"]

# ------------------------------------------------------------------------

LABEL maintainer="Science Platforms <dmd_octarine@stsci.edu>"

# Environment variables
ENV MKL_THREADING_LAYER="GNU"

# conda related env vars
ENV CONDA_DIR=/opt/conda
ENV SHELL=/bin/bash
ENV PATH=${CONDA_DIR}/bin:${PATH}
ENV CFLAGS="-fcommon -fpic"
ENV PIP_TOOLS_CACHE_DIR=$HOME/.cache/pip

ARG TZ='America/New_York'
ARG DEBIAN_FRONTEND=noninteractive

ARG USE_FROZEN=1
ENV USE_FROZEN=$USE_FROZEN

ARG PIP_SWITCHES=""
ENV PIP_SWITCHES=$PIP_SWITCHES

# Enable easy swap of conda with e.g. mamba
ARG CONDA_VER=mamba
ENV CONDA_VER=${CONDA_VER}

ARG MAMBA_ROOT_PREFIX=/opt/conda
ENV MAMBA_ROOT_PREFIX=${MAMBA_ROOT_PREFIX}

ARG USER_CACHE_DIRS=""
ENV USER_CACHE_DIRS="${USER_CACHE_DIRS}"

# These are duplicated in jupyter/docker-stacks so need to be changed
# in both locations.  Better than hard coding in scripts though.
ENV NB_UID=1000
ENV NB_GID=100

ENV KERNEL_SHELL=bash

# ------------------------------------------------------------------------
# Make sure user cache directories exist before RUN caching uses then as mount points

USER root

RUN for DIR in ${USER_CACHE_DIRS};  do mkdir -p ${DIR}; chown -R $NB_UID:$NB_GID ${DIR}; done

# ------------------------------------------------------------------------
# Breaking into separate runs will build slower but also defines storage
# consumption in docker history.
#
COPY common-scripts/apt-install  /opt/common-scripts/apt-install
RUN /opt/common-scripts/apt-install \
    apt-utils \
    tzdata \
    ca-certificates \
    openssl \
    wget \
    vim

# Misc system tools
RUN /opt/common-scripts/apt-install \
        tree \
        curl \
        wget \
        rsync \
        locales \
        less \
        ssh \
        htop \
        sysstat \
        net-tools \
        rename \
        stress-ng \
        libxcomposite1 \
        libxdamage1 \
        libgtk-3-0t64 \
        libatk1.0-0t64

RUN /opt/common-scripts/apt-install --no-install-recommends \
        groff

# S/W Development Tools
RUN /opt/common-scripts/apt-install \
        build-essential \
        gfortran \
        automake \
        libtool \
        make \
        cmake \
        vim \
        emacs-nox \
        libfftw3-dev \
        libatlas-base-dev \
        libcurl4-openssl-dev \
        libxml2 \
        libxml2-dev \
        libxslt1.1 \
        libxslt1-dev \
        graphviz \
        libopenblas-dev \
        zlib1g-dev \
        git \
        jq

# Install Rust language
# RUN /opt/common-scripts/apt-install cargo rustc

# Libraries for FITS, DS9, ML
RUN /opt/common-scripts/apt-install \
        file \
        libcfitsio-bin \
        libcfitsio-dev \
        apt-file \
        libxpa-dev \
        libxt-dev \
        libbz2-dev

# Uninstall sudo:  hub users cannot use, security risk,  misleading terminal instructions
RUN DEBIAN_FRONTEND=noninteractive && \
    apt-get update && \
    SUDO_FORCE_REMOVE=yes apt-get remove --yes sudo && \
    apt autoremove --yes

# YYYY SEC
#       nvidia-cuda-toolkit

# Latex
# RUN /opt/common-scripts/apt-install \
#        texlive-latex-recommended \
#        cm-super

# YYYY SEC
# RUN apt-get update && \
#    apt-get remove --yes libpdfbox-java libfontbox-java && \
#    apt autoremove --yes

# ------------------------------------------------------------------------
RUN curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" && \
    unzip awscliv2.zip && \
    ./aws/install && \
    rm -rf awscliv2.zip aws

# ==================== Begin pip & conda installs =======================

USER root

# Load conda profile scripts by default, symlink target doesn't exist for a bit
# RUN ln -s ${CONDA_DIR}/etc/profile.d/${CONDA_VER}.sh /etc/profile.d/${CONDA_VER}.sh
# replaced by 'eval "$(mamba shell hook --shell ${KERNEL_SHELL})"' wherever .sh was sourced
# https://www.perplexity.ai/search/is-this-eval-mamba-shell-hook-fmxh4Ga8TLm2ewBTvK_2cw#0

# ------------------------------------------------------------------------

# Keep Xfce directories out of home and set up shortcuts for DS9.
#COPY user-dirs.defaults /etc/xdg/user-dirs.defaults

COPY bash.bashrc /tmp
RUN cat /tmp/bash.bashrc >> /etc/bash.bashrc

# For ENV_BASH definition for non-login shells
COPY bash.env /etc/bash.env
ENV BASH_ENV=/etc/bash.env

COPY nb-wrangler.rc  /etc/nb-wrangler.rc

USER root
RUN source /etc/nb-wrangler.rc && mkdir -p ${NBW_PANTRY} && chown -R ${NB_UID}:${NB_GID} ${NBW_PANTRY}

# ----------------------------------------------------------------------
# Set up astroquery and ds9 desktop short-cut, will be further
# augmented by specific deployments

USER ${NB_UID}:${NB_GID}
COPY --chown=${NB_UID}:${NB_GID}  common-scripts/ /opt/common-scripts
COPY --chown=${NB_UID}:${NB_GID}  common-env/ /opt/common-env
COPY --chown=${NB_UID}:${NB_GID}  default-home-contents/   /etc/default-home-contents
COPY --chown=${NB_UID}:${NB_GID}  tools/  /opt/tools/
COPY --chown=${NB_UID}:${NB_GID} VERSION /opt
COPY --chown=${NB_UID}:${NB_GID} HASH /opt

# ----------------------------------------------------------------------

# Install nb-wrangler in base environment

USER ${NB_UID}:${NB_GID}
WORKDIR /tmp

# Copy the wrangler spec for this build to the /tmp directory where it is used for the
# sole purpose of installing the specific version of nb-wrangler it defines either as
# a wrangler spec system setting or deployment_override setting.  Thus during development,
# if you set up a dev_override for the wrangler, this section of code will install your
# version of wrangler (e.g. your-repo/nb-wrangler@dev) instead of the current primary
# repo/branch,  e.g. spacetelescope/nb-wrangler@main
COPY nbw-wrangler-spec.yaml /tmp/nbw-wrangler-spec.yaml

# ----- RUN source /opt/common-scripts/env-activate base && \
# -----     curl https://raw.githubusercontent.com/spacetelescope/nb-wrangler/refs/heads/main/nb-wrangler  >nb-wrangler && \
# -----     chmod +x nb-wrangler && \
# -----     export NBW_DEV=1 && \
# -----     export NBW_SPEC=/tmp/nbw-wrangler-spec.yaml && \
# -----     export WRANGLER_URL=$(./nb-wrangler resolve-repo ${NBW_SPEC}) && \
# -----     export WRANGLER_REF=$(./nb-wrangler resolve-ref ${NBW_SPEC}) && \
# -----     git clone ${WRANGLER_URL} nb-wrangler-tool && \
# -----     cd nb-wrangler-tool && \
# -----     git checkout ${WRANGLER_REF} && \
# -----     pip install . && \
# -----     cp nb-wrangler /opt/tools && \
# -----     cd .. && \
# -----     /opt/common-scripts/env-clean && \
# -----     rm -rf nb-wrangler-tool

USER root
RUN source /etc/nb-wrangler.rc && \
    mkdir -p ${NBW_ROOT} ${NBW_ROOT}/temps && \
    chown -R ${NB_UID}:${NB_GID} ${NBW_ROOT} ${NBW_ROOT}/temps && \
    chmod -R 775 ${NBW_ROOT} ${NBW_ROOT}/temps && \
    chmod -R g+s ${NBW_ROOT} ${NBW_ROOT}/temps

# ----------------------------------------------------------------------

USER root
RUN for DIR in ${USER_CACHE_DIRS};  do mkdir -p ${DIR}; chown -R $NB_UID:$NB_GID ${DIR}; done

RUN chown -R ${NB_UID}:${NB_GID} $HOME /opt/conda && \
    fix-permissions $HOME /opt/conda

USER ${NB_UID}:${NB_GID}
