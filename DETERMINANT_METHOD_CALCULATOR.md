disp("Welcome to Shawn Malinao's Determinant Method Calculator where it calculates the solutions with said method");

%%  1) Loop Back
function [Continue_user, Continue_user_validation] = Loop_Back ()
Continue_user = "";
Continue_user_validation = 1;
end
%%  2) To Loop Back?
function [Continue_user, Continue_user_validation] = User_prompt_Loop_back (Continue_user)
if Continue_user == "Y"
    Continue_user = "Y";
    Continue_user_validation = 1;
elseif Continue_user == "N"
    Continue_user = "N";
    Continue_user_validation = 1;
    return
else
    Continue_user = input("Would you like to Continue? Y/N", 's');
    Continue_user_validation = 0;
end
end

Continue_user = "Y";
Continue_user_validation = 1;
B_checker = 0;

while Continue_user == "Y"
    [Continue_user, Continue_user_validation] = Loop_Back ();

    size_of_matrix = input('Enter the size of the square matrix: ');
    A = zeros(size_of_matrix);
    disp('Enter elements of the matrix:');
    for i = 1:size_of_matrix
        for j = 1:size_of_matrix
            prompt = sprintf('Enter element A(%d,%d): ', i, j);
            A(i,j) = input(prompt);
        end
    end
    disp("Here's Matrix A ");
    disp(A);

    B = zeros(j, 1);
    for i = 1:j
        B(i) = input(['Enter the value for element in row ', num2str(i), ': ']);
    end

    disp("Here's your system of equations in matrix form")
    disp ([A, B]);

    det_A = det(A);

    if det_A == 0
        disp('Determinant of coefficient matrix A is zero. Solution cannot be calculated.');
        continue;
    end

    num_variables = size(A, 2);
    solutions = zeros(num_variables, 1);

    for k = 1:num_variables
        Ak = A;
        Ak(:, k) = B;
        det_Ak = det(Ak);
        solutions(k) = det_Ak / det_A;
    end

    disp('Solutions:');
    for i = 1:num_variables
        fprintf('variable_%d: %.6f\n', i, solutions(i));
    end
    disp("Made by: Shawn Michael M. Malinao BSME 2");


    while Continue_user_validation == 1
        [Continue_user, Continue_user_validation] = User_prompt_Loop_back (Continue_user);
    end
end

while Continue_user_validation == 1
    [Continue_user, Continue_user_validation] = User_prompt_Loop_back (Continue_user);
end
