Skip callbacks in Factory: 

    after(:build) do |organization|
      organization.class.skip_callback(:create, :after, :create_organization_project, raise: false)
    end