========= Question 1 ============

class Array

  def my_map

    output = []

    self.each { |e| output << yield(e) }

    return output

  end

end

a = [1, 2, 3, 4]

a.my_map do |x|
  x + 1
end

#=> [2, 3, 4, 5]

a = [1, 2, 3, 4]

a.my_map(&:to_s)

#=> ["1", "2", "3", "4"]