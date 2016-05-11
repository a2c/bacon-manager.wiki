# How to use the Rest Generator

## composer.json
    "require": {
        ...
        "friendsofsymfony/rest-bundle": "*",
        "jms/serializer-bundle" : "*"
    },

##AppKernel

    new Bacon\Custom\RestBundle\BaconCustomRestBundle(),
    new FOS\RestBundle\FOSRestBundle(),
    new JMS\SerializerBundle\JMSSerializerBundle()

## config.yml ( with json as default response )

    fos_rest:
        param_fetcher_listener: true
        allowed_methods_listener: true
        body_listener: true
        view:
            view_response_listener:
                enabled:              true
                force:                false
                service:              null
            formats:
                json : true
            templating_formats:
                html: true
            force_redirects:
                html: true
            failed_validation: HTTP_BAD_REQUEST
            default_engine: twig
        routing_loader:
            default_format: json
            include_format: true
        serializer:
            serialize_null:       true





## config/security.yml ( without auth )

        auth:
            pattern: /auth(.*)
            anonymous: true

    access_control: 
        ....
        - { path: ^/auth/login, role: IS_AUTHENTICATED_ANONYMOUSLY }

## config/routing.yml 

    rest : 
        type : rest 
        resource : "routing_rest.yml"
        prefix : /api

    auth_login:
        resource: "@BaconCustomRestBundle/Controller/Rest/AuthRestController.php"
        type:     rest
        prefix : /auth

## config/services.yml

    bacon.rest_generator:
        class: Bacon\Bundle\GeneratorBundle\Rest\RestDoctrineCommand
        tags:
            -  { name: console.command }

# Function

    Now on the console run php bin/console bacon:g:rest and follow the instructions