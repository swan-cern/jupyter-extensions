ARG VERSION_PARENT=v0.0.64

FROM gitlab-registry.cern.ch/swan/docker-images/jupyter/swan:${VERSION_PARENT}

LABEL maintainer="swan-admins@cern.ch"
ARG NB_UID="1000"
ARG BUILD_TAG=daily
ENV VERSION_DOCKER_IMAGE=$BUILD_TAG
ENV RUCIO_JUPYTERLAB_VERSION="40.0.2"

RUN echo "Building swan-cern image with tag ${VERSION_DOCKER_IMAGE} from parent tag ${VERSION_PARENT}."

# User session configuration scripts
# Add scripts to be run before the jupyter server starts
COPY scripts/before-notebook.d/* /usr/local/bin/before-notebook.d/

# Switch to superuser to install packages
USER root

# dask-labextension needs to be installed first so its lab extension
# gets disabled automatically when installing swandask
RUN pip install --no-deps --no-cache-dir dask-labextension==7.0.0

# Install all of our extensions required to access Spark, HDFS and Dask.
# Ignore dependencies because they have already been installed or come from CVMFS
RUN pip install --no-deps --no-cache-dir \
    sparkconnector==3.0.19 \
    sparkmonitor==3.3.0 \
    swanportallocator==2.0.1 \
    swandask==0.0.8 \
    swanmetrics==1.0.9

# Install the Rucio JupyterLab extension
RUN pip install --no-deps --no-cache-dir peewee==4.0.4 rucio-jupyterlab==${RUCIO_JUPYTERLAB_VERSION} && \
    # rucio-jupyterlab creates cache files when building even with --no-cache-dir
    rm -rf "$HOME/.cache/pip"

# Install swandaskcluster in the lib directory that is exposed to notebooks and
# terminals, which need it to do automatic TLS configuration for Dask clients
RUN pip install --no-deps --no-cache-dir --target ${SWAN_LIB_DIR}/nb_term_lib \
    swandaskcluster==3.1.0

RUN pip install --no-cache-dir \
    # Install the jupyter-server-proxy integration for code-server and marimo
    # This auto-registers via entrypoints, adds launcher icon, handles on-demand startup
    jupyter-code-server==1.2 \
    marimo==0.23.3 \
    swan-marimo-proxy==0.1.5 \
    # Install the swan-ml package for Kubeflow integration
    swan-ml==0.4.9

# Add helper scripts
COPY scripts/others/* /srv/singleuser/

# Add dask configuration file
# Dask config: lab extension must use SwanHTCondorCluster
ADD config/dask-labextension.yaml /etc/dask/labextension.yaml

# Install Spark extensions for classic UI
RUN jupyter nbclassic-extension install --py --system sparkconnector && \
    jupyter nbclassic-extension install --py --system sparkmonitor

# Install code-server
RUN curl -fsSL https://code-server.dev/install.sh | sh -s -- --version=4.107.1 --method=standalone --prefix=/usr/local && \
    # The install script do not automatically delete downloaded tarballs after installing
    rm -rf "$HOME/.cache/code-server"

# HTCondor requirements
RUN dnf install -y \
    # required by condor_submit
    perl-Archive-Tar \
    perl-Authen-Krb5 \
    perl-Sys-Hostname \
    perl-Sys-Syslog \
    rclone \
    # Needed by rclone
    fuse3 && \
    dnf clean all && \
    rm -rf /var/cache/dnf
# Required for kerberos authentication to work
ADD config/krb5.conf.no_rdns /etc/krb5.conf.no_rdns

# Import dependency of swandaskcluster, which is required by Dask clients
# created from a notebook/terminal to create a Security object
RUN ln -s $(pip show swanportallocator | grep -oP 'Location: \K.*')/swanportallocator ${SWAN_LIB_DIR}/nb_term_lib

# Create symlinks for the remaining swan extensions, because
# they need to be accessible in the user environment
RUN ln -s $(pip show sparkconnector | grep -oP 'Location: \K.*')/sparkconnector ${SWAN_LIB_DIR}/extensions/ && \
    ln -s $(pip show sparkmonitor | grep -oP 'Location: \K.*')/sparkmonitor ${SWAN_LIB_DIR}/extensions/ && \
    ln -s $(pip show swandask | grep -oP 'Location: \K.*')/swandask ${SWAN_LIB_DIR}/extensions/ && \
    ln -s $(pip show dask-labextension | grep -oP 'Location: \K.*')/dask_labextension ${SWAN_LIB_DIR}/extensions/ && \
    # dependency of dask-labextension
    ln -s $(pip show jupyter-server-proxy | grep -oP 'Location: \K.*')/jupyter_server_proxy ${SWAN_LIB_DIR}/extensions/ && \
    # dependency of jupyter-server-proxy
    ln -s $(pip show simpervisor | grep -oP 'Location: \K.*')/simpervisor ${SWAN_LIB_DIR}/extensions/ && \
    # dependency of rucio-jupyterlab
    ln -s $(pip show rucio-jupyterlab | grep -oP 'Location: \K.*')/rucio_jupyterlab ${SWAN_LIB_DIR}/extensions/

# Grant scripts execution permissions
RUN chmod +x /usr/local/bin/before-notebook.d/*

# Install UV for faster package installation
RUN export XDG_BIN_HOME=/usr/local/bin && \
    curl -LsSf https://astral.sh/uv/install.sh | sh -s -- --no-modify-path && \
    chmod u+x $XDG_BIN_HOME/uv

# Switch back to jovyan to avoid accidental container runs as root
USER ${NB_UID}
