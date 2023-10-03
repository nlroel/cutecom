FROM opensuse/leap:15.5
RUN zypper --non-interactive addrepo http://download.opensuse.org/repositories/devel:/gcc/openSUSE_Leap_15.5/devel:gcc.repo | echo 'a' && \
    zypper --non-interactive addrepo http://download.opensuse.org/repositories/KDE:/Qt6/openSUSE_Leap_15.5/KDE:Qt6.repo | echo 'a' && \
    zypper ref && \ 
    zypper --non-interactive in \
    patterns-kde-devel_qt6 \
    qt6-core-devel \
    qt6-widgets-devel \
    qt6-network-devel \
    qt6-serialport-devel \
    git-core \ 
    python \ 
    clang15
