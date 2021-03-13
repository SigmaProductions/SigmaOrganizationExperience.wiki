Welcome to the SigmaOrganizationExperience wiki!


# User event propagation
When User is created user server emits creation event to the broker. Each of the interested services should subscribe to this event. The same for deletion. This assures that each microservice is independent of User Service