```rb
# copy this into lib/tasks/setup.rake
# make prompt
# bin/bundle exec rake setup:all
namespace :setup do
  desc "Set up the development environment"
  task all: :environment do
    puts "\n\n"
    puts "Setting up the development environment..."
    password = PasswordGenerator.call
    puts "SAVE THIS PASSWORD: #{password}"
    puts "\n\n"


    puts "Checking local authorities exist..."
    local_authority_names = LocalAuthority.pluck(:subdomain).join(", ")
    puts "Local authorities: #{local_authority_names}"
    puts "\n\n"

    puts "Giving local authorities data to make them active..."
    southwarkLa = LocalAuthority.find_by(subdomain: 'southwark')
    southwarkLa.update(reviewer_group_email: 'fg-dev@tpximpact.com', email_reply_to_id: SecureRandom.uuid, notify_api_key: SecureRandom.uuid)
    if southwarkLa.errors.any?
      puts "Failed to update local authority: #{southwarkLa.subdomain}, #{southwarkLa.errors.full_messages.join(", ")}"
    else
      puts "Updated local authority: #{southwarkLa.subdomain}"
    end
    puts "southwarkLa: #{southwarkLa.active}"

    puts "\n\n"


    puts "Creating legislation..."
    our_legislation = Legislation.create(
      title: 'Guinea Pig Accommodation Act 2025',
      description: 'This Act sets out requirements for the appropriate housing of guinea pigs in the United Kingdom, ensuring their accommodation meets welfare standards that protect them from adverse weather, predators, and unsuitable living conditions.' 
    )
    if our_legislation.persisted?
      puts "Legislation created - #{our_legislation.title}"
    else
      puts "Failed to create legislation: #{our_legislation.errors.full_messages.join(", ")}"
    end
    puts "\n\n"

    puts "Enabling application types..."
    puts "Go to http://config.bops.localhost:3000/application_types and activate all application types!"
    # @todo this:
    # active_application_types = ApplicationType.active
    # if active_application_types.empty? 
    #   inactive_application_types = ApplicationType.inactive
    #   inactive_application_types.each do |application_type|
    #     application_type.update(legislation_id: our_legislation.id, status: "active")
    #     if application_type.errors.any?
    #       puts "Failed to enable application type: #{application_type.name}, #{application_type.errors.full_messages.join(", ")}"
    #     else
    #       puts "Enabled application type: #{application_type.name}"
    #     end
    #   end
    #   puts "#{ApplicationType.active.count}"
    # end

    puts "\n\n"


    puts "Creating global user..."  
    user = User.create(
      name: "Al Powerful", 
      local_authority: nil, 
      otp_required_for_login: false, 
      role: "global_administrator", 
      email: "global_administrator@example.com", 
      confirmed_at: Time.zone.now, 
      password: password
    )

    if user.persisted?
      puts "Global User created - #{user.email}"
    else
      puts "Failed to create user: #{user.errors.full_messages.join(", ")}"
    end
    puts "\n"
    puts "global_administrator@example.com\n#{password}\nhttp://config.bops.localhost:3000/users/sign_in"
    puts "\n\n"


    puts "Update all the southwark user passwords so we can login..."
    southwark_users = User.where(local_authority_id: southwarkLa.id)
    southwark_users.each do |user|
      user.update(password: password, otp_required_for_login: false, confirmed_at: Time.zone.now)
      if user.errors.any?
        puts "Failed to update user: #{user.email}, #{user.errors.full_messages.join(", ")}"
      else
        puts "Updated user: #{user.email}"
      end
      puts "\n\n"
      puts "#{user.email}\n#{password}\nhttp://southwark.bops.localhost:3000/users/sign_in"
    end

    puts "\n\n"


    puts "Getting API token..."
    api_user = ApiUser.find_by(name: 'southwark')
    token = api_user.token
    puts "\n"
    puts "token: #{token}\nhttp://southwark.bops.localhost:3000/api/docs/index.html?urls.primaryName=API%20V2%20Docs"

  

    puts "\n\n"


    puts "Setup complete!"
  end
end
```
