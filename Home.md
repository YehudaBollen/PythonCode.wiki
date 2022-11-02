'''
print('Make guess number '+str(counter2)+'. ')
time.sleep(2)
while counter2 <6:
  first_guess = input('What was guess number '+str(counter2)+'? ' )
  first_guess_list = list(first_guess)
  word_list.remove(first_guess)
  correct_letter = input('Were there any correct letters? [y/n] ')
if correct_letter == 'y':
      num_corr_letters = int(input('How many correct letters were there? '))
      if num_corr_letters <= 4:
        counter = 1
        while counter <= num_corr_letters:
          corr_letter = input('What was letter number '+str(counter)+'? ')
          counter += 1
      elif correct_letter == '5':
        print('Congrats, you won!!!')
elif correct_letter == 'n':
  print('Enter in a second guess.')
  time.sleep(2)
  second_guess = input('What was your second guess?')
  second_guess_list = list(second_guess)
  word_list.remove(second_guess)
  correct_letter = input('Were there any correct letters? [y/n] ')
  if correct_letter == 'y':
     num_corr_letters = int(input('How many correct letters were there? '))
     counter2 = 1
     while counter2 <= num_corr_letters:
       corr_letter = input('What was letter number '+str(counter2)+'? ')
       counter2 += 1
  elif correct_letter == 'n':
     print('Enter in a third guess.')
     time.sleep(2)
     third_guess = input('What was your third guess?')
     third_guess_list = list(third_guess)
     word_list.remove(third_guess)
     correct_letter = input('Were there any correct letters? [y/n] ')
     if correct_letter == 'y':
       num_corr_letters = int(input('How many correct letters were there? '))
       counter2 = 1
       while counter2 <= num_corr_letters:
         corr_letter = input('What was letter number '+str(counter2)+'? ')
         counter2 += 1
     elif correct_letter == 'n':
       print('Enter in a fourth guess.')
       time.sleep(2)
       fourth_guess = input('What was your fourth guess?')
       fourth_guess_list = list(fourth_guess)
       word_list.remove(fourth_guess)
       correct_letter = input('Were there any correct letters? [y/n] ')
       if correct_letter == 'y':
         num_corr_letters = int(input('How many correct letters were there? '))
         counter2 = 1
         while counter2 <= num_corr_letters:
           corr_letter = input('What was letter number '+str(counter2)+'? ')
           counter2 += 1
       elif correct_letter == 'n':
         print('Enter in a fifth guess.')
         time.sleep(2)
         fifth_guess = input('What was your fifth guess?')
         fifth_guess_list = list(fifth_guess)
         word_list.remove(fifth_guess)
         correct_letter = input('Were there any correct letters? [y/n] ')
         if correct_letter == 'y':
           num_corr_letters = int(input('How many correct letters were there? '))
           counter2 = 1
           while counter2 <= num_corr_letters:
             corr_letter = input('What was letter number '+str(counter2)+'? ')
             counter2 += 1
         elif correct_letter == 'n':
           print('Enter in a final guess.')
           time.sleep(2)
           correct_guess = input('Did you get it? [y/n] ')
           if correct_guess == 'y':
              print('Congrats, you won!!!')
           elif correct_guess == 'n':
             print('You lost ;\( Try again tomorrow.')
             sys.exit
  '''
#This asks if any letters were in the right position and if so what position they're are in
'''corr_position = input('Were any letters in the right position? [y/n]? ')
if corr_position == 'y':
  NLCR = int(input('How many letters were in the correct position? '))
  counter3 = 1
else:
  pass
while corr_position == 'y' and counter2 <= NLCR:
  LICP = input('Enter in the index position of the letters in the correct positions. ')
  counter3 += 1
#This gets all words with the correct letters in them, splits them into their letters, and puts them in a list
for word in word_list:
    for letter in word:
      if letter in word == corr_letter:
        split_word = list(word)
        possible_words.append(split_word)
print(possible_words)
'''