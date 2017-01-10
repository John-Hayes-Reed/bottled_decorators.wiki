module TheDecorator

  def self.call(*args)
    new(*args)
  end

  def initialize(decorated, **options)
    @decorated = decorated
    options.each do |option_key, option_val|
      self.instance_variable_set("@#{option_key}", option_val)
    end
  end

  def method_missing(method, *args)
    send :define_singleton_method, method do
      return @decorated.send(method)
    end
    self.send(method)
  rescue NoMethodError => e
    raise NoMethodError.new("Method #{method} was not found in the decorator, or the decorated objects", 'NoMethodError')
  end

end

class BottledDecorator
  include TheDecorator

  def user_name
    "#{@decorated.user_name}?"
  end

end