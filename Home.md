public class Main extends Jframe {
	public Main () {
		setContentPane(MainPanel);
		setTitle("Simples GUI App");
		setDefaltCloseOperation(EXIT_ON_CLOSE);
		setSize(300,200);
		setLocationRelativeTo(null);
		setVisible(true);
		clickMeButton.addActionListener(new ActionListener() {
			@Override
			public void actionPerformed(ActionEvent e) {
				String firstName = textField1.getText();
				JOptionPane.showMessegeDialog(Main.this, "Welcome: " + firstName);
});
	}

psvm = public static void main (String[] args) {
		new Main();
	}
}

JPanel: Painel básico que pode conter outros componentes.
JButton: Botões interativos.
JLabel: Rótulos de texto (não interativos).
JTextField: Campo de texto para entrada de dados.
JPasswordField: Campo de senha, similar ao JTextField, mas oculta os caracteres.
JComboBox: Caixa de combinação (dropdown) para selecionar opções.
JList: Lista de itens.
JCheckBox: Caixa de seleção.
JRadioButton: Botões de rádio (botões de seleção única).
JTextArea: Área de texto para múltiplas linhas.
JScrollPane: Permite rolar conteúdos dentro de um painel.
