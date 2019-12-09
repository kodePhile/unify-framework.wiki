## Overview

Unify container is a lightweight inversion of control container that maintains the pool of application components and provides the necessary context for them to interact.

The container manages, for the most part, the instantiation, configuration, initialization, sharing and termination of components. It does not provide any other major system functionality. All other core system functionality like transaction management, data persistence, task scheduling and intra-cluster communication, for instance, are provided indirectly by specialized components and not by the container itself.
